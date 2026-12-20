---
title: "Casesmith : concevoir des boîtiers imprimables en 3D directement dans le navigateur"
summary: "Présentation de Casesmith, un outil open source de conception paramétrique de boîtiers pour l'impression 3D, propulsé par Manifold 3D (WASM) et Three.js."
date: 2026-12-20T17:00:00+01:00
draft: false
tags: ['3d-printing', 'cad', 'casesmith', 'manifold', 'threejs', 'wasm', 'open-source']
pin: false
---

# Casesmith : concevoir des boîtiers imprimables en 3D directement dans le navigateur

J'ai créé **Casesmith** parce que je cherchais un moyen simple de concevoir des boîtiers sur mesure pour mes projets électroniques.

Il existe déjà plusieurs outils pour ça, mais je voulais quelque chose de simple à utiliser, qui ne nécessite pas d'installation et qui ne soit pas limité aux boîtiers pour PCB.

- **Essayer Casesmith** : https://dmachard.github.io/casesmith/
- **Code source** : https://github.com/dmachard/casesmith

Tout fonctionne directement dans le navigateur : pas d'installation, pas de compte et pas de traitement dans le cloud.

## L'idée de départ

L'idée est assez simple : partir d'une boîte paramétrique ou importer un PCB pour construire un boîtier autour.

On ajuste les dimensions, les découpes, les fixations et le couvercle, puis on exporte le résultat pour l'impression 3D.

Les différents types de couvercles et de fixations sont conçus pour pouvoir être imprimés sans supports dans la plupart des cas.

## Ce que Casesmith propose aujourd'hui

### Formes et structure

- Boîtiers rectangulaires, ronds (avec option de méplat) et consoles inclinées (5° à 35°).
- Coins droits, arrondis ou chanfreinés.
- Épaisseur de fond réglable et option empilable.
- Compartiments verticaux, horizontaux ou en grille.
- Fixations murales M2/M3/M4, encoches en trou de serrure, clips pour rail DIN et pieds clipsables.
- Nervures anti-torsion, poignées déplaçables et ventilation passive.
- Différents motifs de surface : cannelures, anneaux, chevrons, losanges, etc.

### Couvercles et fermetures

- Snap-fit avec lèvre d'alignement et jeu réglable.
- Couvercles coulissants avec rainure interne ou queue d'aronde.
- Couvercles vissés (M2/M3/M4, 2, 4 ou 6 plots).
- Support des inserts laiton (heat-set).
- Fermetures magnétiques et boîtiers clamshell.
- Couvercles à charnière avec butée d'ouverture et loquet frontal.
- Couvercles en dôme ou boîtiers ouverts.

### Import PCB et personnalisation

- Import de PCB EasyEDA Standard (.json), EAGLE (.brd) et KiCad (.kicad_pcb).
- Plusieurs modèles de PCB sont également disponibles directement dans l'outil.
- Import de modèles 3D (OBJ/ZIP) et de photos calibrées pour positionner les connecteurs.
- Entretoises automatiques et gestion de plusieurs PCB.
- Découpes libres ou via des presets (USB-C, SMA, OLED, RJ45, interrupteurs, LEDs).
- Ajout de texte gravé ou en relief.
- Bibliothèque d'icônes et import de fichiers SVG.

### Édition dans le navigateur

- Interaction directe avec le modèle 3D pour ajouter des découpes, déplacer des éléments ou mesurer des arêtes.
- Vues éclatée, fermée et en coupe (X/Y/Z).
- Annuler / rétablir.
- Thèmes clair et sombre.
- Interface en français et en anglais.

## Export et choix techniques

Casesmith est développé en **TypeScript** et utilise :

- [Manifold 3D](https://github.com/elalish/manifold) (WASM) pour les opérations booléennes sur les maillages.
- [Three.js](https://threejs.org/) pour le rendu 3D.

Les projets sont sauvegardés au format `.casesmith.json`.

Les modèles peuvent être exportés en **STL** ou **3MF**.