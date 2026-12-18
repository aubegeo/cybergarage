---
title: "Yosys : suivre pas à pas la synthèse d'un FIFO Verilog vers un FPGA iCE40"
category: fpga
date: 2026-12-18
author: Geoffrey Aubert
tags: ["yosys", "fpga", "synthese", "verilog", "ice40", "open-source"]
summary: "Yosys, l'outil de synthèse HDL open source maintenu par YosysHQ, transforme du Verilog en netlist de cellules matérielles. En suivant le walkthrough officiel synth_ice40 sur un petit FIFO, on voit chaque passe à l'œuvre : hierarchy, proc, flatten, opt, memory, puis le mapping vers les LUT, flip-flops et blocs RAM de l'iCE40."
readTime: 8
---

Quand on vient du logiciel, la synthèse matérielle ressemble souvent à une boîte noire : on donne du Verilog à un outil propriétaire, et il en ressort, des minutes plus tard, un fichier qui configure un FPGA. Ce qui se passe entre les deux reste flou. [Yosys](https://yosyshq.readthedocs.io/projects/yosys/en/latest/introduction.html) a un intérêt pédagogique rare : c'est un outil open source dont chaque étape est une commande que l'on peut lancer à la main, puis observer.

La documentation officielle le présente comme ayant été décrit comme « the GCC of hardware synthesis ». Cet article suit le [walkthrough officiel « Synthesis starter »](https://yosyshq.readthedocs.io/projects/yosys/en/latest/getting_started/example_synth.html), qui fait passer un petit FIFO par le script de synthèse iCE40, `synth_ice40`, une commande après l'autre.

## Ce qu'est Yosys, et ce qu'il n'est pas

D'après sa documentation, Yosys est né d'un projet de bachelor de Claire Wolf, à l'origine pour la synthèse vers une architecture reconfigurable à gros grain (CGRA). Il gère aujourd'hui entièrement « the synthesizable subset of Verilog-2005 ». Il est publié sous licence ISC et maintenu par YosysHQ.

Le rôle de l'outil est défini avec précision : il prend « a behavioural design description as input » et produit en sortie une description au niveau RTL, porte logique ou porte physique. La documentation détaille aussi ses usages et ses limites :

| Ce que Yosys fait | Ce que Yosys ne fait pas |
|---|---|
| Lire et traiter (la majeure partie du) Verilog-2005 | Traiter des langages de haut niveau (C/C++/SystemC) |
| Toutes sortes d'opérations sur la netlist (RTL, logique, portes) | Le placement-routage : c'est le rôle de **nextpnr** |
| Optimisations logiques et mapping de portes avec **ABC** | Servir de vérificateur de syntaxe fiable : utiliser **Verilator** |
| Convertir du Verilog vers d'autres formats (BLIF, BTOR…) | |

Associé à nextpnr, Yosys permet de programmer certains FPGA avec une chaîne entièrement open source, de bout en bout : les Lattice iCE40 et ECP5. Il assure aussi la partie synthèse du flot ASIC OpenLane, qui cible le PDK open source SkyWater 130 nm.

## Le design d'exemple : un FIFO et son compteur d'adresses

Le walkthrough s'appuie sur un fichier `fifo.v` qui contient deux modules. Le premier, `addr_gen`, est un compteur d'adresses avec reset asynchrone :

```verilog
// address generator/counter
module addr_gen
#(  parameter MAX_DATA=256,
	localparam AWIDTH = $clog2(MAX_DATA)
) ( input en, clk, rst,
	output reg [AWIDTH-1:0] addr
);
	initial addr = 0;

	// async reset
	// increment address when enabled
	always @(posedge clk or posedge rst)
		if (rst)
			addr <= 0;
		else if (en) begin
			if ({'0, addr} == MAX_DATA-1)
				addr <= 0;
			else
				addr <= addr + 1;
		end
endmodule //addr_gen
```

Le module principal, `fifo`, déclare une mémoire `reg [7:0] data [MAX_DATA-1:0]` lue de façon synchrone avant l'écriture. Il instancie deux `addr_gen`, un pour l'écriture (`fifo_writer`) et un pour la lecture (`fifo_reader`), et tient un compteur `count` d'éléments présents.

Premier conseil pratique de la documentation : le frontend `read_verilog` traite bien le Verilog valide, mais « it does not provide very good error handling or reporting ». Il est donc recommandé de passer d'abord le fichier dans Verilator :

```bash
verilator --lint-only fifo.v
```

## Étape 1 — Charger et élaborer : `hierarchy` puis `proc`

`yosys fifo.v` ouvre un shell interactif et convertit le code en arbre syntaxique abstrait (AST). Vient ensuite la section `begin` de `synth_ice40` :

```text
read_verilog -D ICE40_HX -lib -specify -DTIMING=1 +/ice40/cells_sim.v
hierarchy -check -top <top>
proc
```

La première ligne charge les modèles de cellules iCE40, utiles pour instancier directement des blocs propres à la plateforme, comme une PLL `SB_PLL40_CORE`. La documentation insiste sur l'ordre : `hierarchy` « should always be the first command after the design has been read ». Cette commande fixe le module de tête (avec l'attribut `top`) et élimine les modules inutilisés. Avec `-check`, elle renvoie une erreur si un module non-blackbox n'a pas d'implémentation.

Juste après `hierarchy`, les opérations simples sont déjà devenues des cellules (`$add` pour `addr + 1`, `$eq` pour la comparaison). La logique de contrôle (`if … else`) et les éléments mémoire restent en revanche dans des « processes » (`PROC`). C'est `proc` qui les convertit en multiplexeurs et en registres : les `if` deviennent des cellules `$mux`, et le registre devient une cellule `$adff`, c'est-à-dire un flip-flop à reset asynchrone.

Un détail que la doc met en avant : l'affectation `initial addr = 0` laisse un fil flottant, car elle « is not synthesizable ». On nettoie avec `opt_expr; clean`. `opt_expr` fait du *constant folding* : la constante 255 du comparateur est ainsi réduite de 32 à 8 bits (`8'11111111`). Le raccourci `;;` placé après une commande équivaut à appeler `clean`.

## Étape 2 — Aplatir puis optimiser la représentation « coarse-grain »

La section suivante enchaîne `check`, `flatten`, `tribuf -logic` et `deminout`. `check` ne modifie rien mais repère tôt les problèmes évidents, pour « fail faster ». `flatten` fusionne la hiérarchie, ce qui permet des optimisations entre modules qui seraient sinon manquées.

On entre ensuite dans la représentation *coarse-grain* : les cellules sont des opérateurs au niveau du mot, de largeur paramétrable. C'est le moment de la propagation de constantes, de la réduction de largeur et de l'inférence des machines à états, des DSP et des mémoires. Quelques passes du walkthrough sont parlantes :

- **`opt_dff`** absorbe un `$mux` dans le flip-flop : le `$adff` devient un `$adffe`, avec un signal d'enable.
- **`wreduce`** réduit la largeur des opérations. Sur l'incrément d'adresse, il retire par exemple les 31 bits de poids fort (sur 32) du port B de la cellule `$add`.
- **`memory_dff`** fusionne le registre de sortie avec la lecture mémoire : le `$memrd` asynchrone devient un `$memrd_v2` synchrone, relié à `clk`.
- **`alumacc`** transforme les `$add`/`$sub` en cellules `$alu`. Sur ce design, la sortie indique `created 4 $alu and 0 $macc cells`.
- **`memory_collect`** (appelée par la macro `memory`) réunit les lectures et écritures de `data` en une seule cellule `$mem_v2`.

Pour le mapping DSP (`ice40_dsp`, vers le `SB_MAC16`), la documentation précise qu'il n'est fait que si `synth_ice40` est appelé avec `-dsp`.

## Étape 3 — Mapper vers le matériel iCE40

Les dernières sections dépendent fortement de l'architecture cible :

1. **RAM** (`memory_libmap`, `techmap`, `ice40_braminit`) : le `$mem_v2` générique devient un bloc `SB_RAM40_4K`. Un `$mux` supplémentaire apparaît sur `rdata`. La raison donnée par la doc : le FIFO a été écrit en *read-before-write*, alors que le `SB_RAM40_4K` a un comportement indéfini si l'on lit et écrit la même adresse dans le même cycle. Yosys ajoute donc la logique nécessaire pour respecter la sémantique du Verilog.
2. **Arithmétique** (`ice40_wrapcarry`, `techmap`, `opt -fast`, `ice40_opt`) : les cellules multi-bits éclatent en primitives d'un bit.
3. **Flip-flops** (`dfflegalize`, `techmap`, `simplemap`…) : les `$_DFFE_PP0P_` deviennent des `SB_DFFER`.
4. **LUT** : le flot iCE40 utilise `abc9` plutôt que `abc`, et les `$lut` génériques finissent en `SB_LUT4`, avec des `SB_CARRY` pour les chaînes de retenue.

## Vérifier le résultat avec `stat`

La section finale (`autoname`, `hierarchy -check`, `stat`, `check -noinit`, `blackbox =A:whitebox`) sert de contrôle. Selon la documentation, `stat` est utile « for checking resource utilization ». Pour le FIFO, la sortie attendue ressemble à ceci :

```text
yosys> stat -top fifo
      140 cells
        2   $scopeinfo
       26   SB_CARRY
       26   SB_DFF
       25   SB_DFFER
       60   SB_LUT4
        1   SB_RAM40_4K
```

La doc propose une lecture de bon sens : la mémoire doit utiliser de la RAM dédiée. Si l'on voyait beaucoup de flip-flops à la place du `SB_RAM40_4K`, « we might suspect something was wrong ». Lancé juste après `read_verilog`, le même `stat` montrait encore 3 processes, une mémoire de 2048 bits et deux sous-modules `addr_gen`.

En sortie, le flot iCE40 propose `write_blif`, `write_edif` et `write_json`. Le JSON produit par `synth_ice40 -top fifo -json fifo.json` peut ensuite être chargé dans nextpnr pour le placement-routage.

## Scripter le flot

Tout ce qui précède peut aller dans un fichier `.ys` : une commande par ligne, `#` pour les commentaires. On peut aussi tout passer en ligne de commande avec `-p`, les commandes étant séparées par `;`. L'exemple officiel :

```bash
yosys -p 'read_verilog fifo.v; :this is a comment; prep'
```

Deux pièges sont signalés par la documentation. L'espace après le point-virgule est obligatoire (`log a;log b` n'affiche pas ce qu'on attend). Et il faut des guillemets simples, car des shells comme bash interprètent `!` et `$` entre guillemets doubles. Autre astuce utile : `synth_ice40 -top fifo -run :map_ram` exécute le script depuis le début jusqu'à la section `map_ram` incluse, pour inspecter un état intermédiaire.

*Avis personnel :* pour un développeur logiciel, c'est cette transparence qui rend Yosys précieux. Chaque transformation est une commande nommée, avec son aide (`help <commande>`), et on peut s'arrêter à n'importe quel endroit du pipeline pour regarder le circuit, comme on lirait la représentation intermédiaire d'un compilateur.

## Sources

- **Source officielle** : YosysHQ, documentation Yosys, « Synthesis starter » (walkthrough `synth_ice40`), https://yosyshq.readthedocs.io/projects/yosys/en/latest/getting_started/example_synth.html
- **Source officielle** : YosysHQ, documentation Yosys, « What is Yosys », https://yosyshq.readthedocs.io/projects/yosys/en/latest/introduction.html
- **Source officielle** : YosysHQ, documentation Yosys, « Scripting in Yosys », https://yosyshq.readthedocs.io/projects/yosys/en/latest/getting_started/scripting_intro.html
- Portail de documentation YosysHQ : https://yosyshq.readthedocs.io/en/latest/
