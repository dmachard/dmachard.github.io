---
title: "Transformer une vieille tablette Nexus en console rétro"
summary: "Remise à zéro, installation d'émulateurs avec ADB et transfert de jeux sur une tablette Nexus de 2013."
date: 2026-11-29T00:00:00+01:00
draft: false
tags: ['android', 'retrogaming', 'adb']
pin: false
---

# Transformer une vieille tablette Nexus en console rétro

Une tablette Nexus de 2013 qui prenait la poussière peut encore servir : avec quelques émulateurs, elle devient une petite console rétro portable. Voici les étapes que j'ai suivies pour la remettre à zéro, installer les applications et copier les jeux.


## Préparer la tablette

J'ai commencé par réinitialiser la tablette pour repartir sur une installation propre. Cette opération efface les données personnelles : sauvegardez ce que vous souhaitez conserver avant de continuer.

Activez d'abord le débogage USB :

1. Ouvrez **Paramètres → À propos de la tablette**.
2. Touchez sept fois **Numéro de build** pour activer les options pour les développeurs.
3. Revenez dans les paramètres, ouvrez **Options pour les développeurs**, puis activez **Débogage USB**.
4. Branchez la tablette à l'ordinateur et autorisez le débogage sur l'écran de la tablette.

## Installer ADB sur Ubuntu

ADB permet d'envoyer des commandes à Android depuis l'ordinateur. Sur Ubuntu, installez les outils avec :

```bash
sudo apt update
sudo apt install adb
```

Vérifiez que la tablette est détectée :

```bash
adb devices
```

Acceptez l'autorisation sur la tablette si elle apparaît. La commande affiche alors son numéro de série. Si plusieurs appareils sont connectés, utilisez ce numéro avec `-s` dans les commandes suivantes.

## Réinitialiser depuis le recovery

Redémarrez dans le mode recovery :

```bash
adb reboot recovery
```

Dans le menu de récupération, choisissez **Wipe data / factory reset**, confirmez, puis redémarrez la tablette. Les intitulés peuvent légèrement différer selon le modèle.

## Installer les émulateurs

J'ai utilisé des émulateurs pour plusieurs consoles :

- **Pizza Boy A** pour les jeux Game Boy Advance ;
- **Snes9x EX+** pour la Super Nintendo ;
- **melonDS** et la version de démonstration de **DraStic** pour la Nintendo DS.

Installez les applications depuis une source officielle et fiable, en vérifiant leur compatibilité avec la version d'Android de la tablette. ADB peut installer un fichier APK déjà obtenu légalement :

```bash
adb -s NUMERO_DE_SERIE install -r chemin/vers/application.apk
```

Remplacez `NUMERO_DE_SERIE` par la valeur affichée par `adb devices`. L'option `-r` réinstalle l'application en conservant ses données quand c'est possible.

## Copier les jeux sur la tablette

Créez un répertoire par console, puis envoyez-y les fichiers depuis l'ordinateur :

```bash
adb -s NUMERO_DE_SERIE shell mkdir -p /sdcard/ROMs/GBA
adb -s NUMERO_DE_SERIE push "Tetris Worlds (Europe).zip" /sdcard/ROMs/GBA/

adb -s NUMERO_DE_SERIE shell mkdir -p /sdcard/ROMs/SNES
adb -s NUMERO_DE_SERIE push "Tetris & Dr. Mario (Europe).zip" /sdcard/ROMs/SNES/

adb -s NUMERO_DE_SERIE shell mkdir -p /sdcard/ROMs/DS
adb -s NUMERO_DE_SERIE push "New Super Mario Bros. (Europe).zip" /sdcard/ROMs/DS/
```

Les noms de fichiers doivent correspondre exactement à ceux présents sur l'ordinateur. En cas d'erreur `cannot stat`, vérifiez le nom du fichier et le dossier courant avec `ls`. Selon l'émulateur, il peut être nécessaire de décompresser l'archive avant de lancer le jeu.

