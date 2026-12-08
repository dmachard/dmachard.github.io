---
title: "Longshot et Zelda sur RX 7800 XT : corriger VK_ERROR_DEVICE_LOST"
summary: "Contournement des crashs du pilote AMD Windows dans Longshot avec une RX 7800 XT, en VM Windows et sur un écran 60 Hz."
date: 2026-12-08T00:00:00+01:00
draft: false
tags: ['longshot', 'zelda', 'amd', 'gpu', 'windows', 'vm']
pin: false
---

# Longshot et Zelda sur RX 7800 XT : corriger VK_ERROR_DEVICE_LOST

Sur une VM Windows équipée d'une **Radeon RX 7800 XT (16 Go de VRAM)** et reliée directement à une TV 60 Hz sans VRR ni FreeSync, Longshot peut planter au chargement de certaines scènes 3D avec l'erreur Vulkan `VK_ERROR_DEVICE_LOST` (`-4`).

Ce réglage vise les pilotes AMD Windows propriétaires utilisant LLPC, par exemple la version 26.11.2. Il permet de conserver les mesh shaders natifs pour la plupart des rendus tout en contournant le chemin qui provoque ces crashs.

## Activer le fallback des task + mesh shaders

Dans le dossier du profil Longshot — celui qui contient `profile.json` — créez ou modifiez le fichier `longshot_env.txt` :

- **Installation portable** : `LongshotLauncher-data\profiles\<profil>\longshot_env.txt`
- **Installation classique** : `%LOCALAPPDATA%\Longshot\data\profiles\<profil>\longshot_env.txt`

Ajoutez cette ligne au fichier :

```text
RX_VK_TASK_MESH_FALLBACK=1
```

Ce réglage bascule uniquement les draws *task + mesh* vers le fallback compute. Les mesh shaders natifs restent utilisés ailleurs. Le fichier du profil est conservé lors des mises à jour.

## Vérifier le réglage

Relancez Longshot et consultez `longshot_log.txt`. Sur la ligne `vk: switches set`, vérifiez que le journal affiche :

```text
RX_VK_TASK_MESH_FALLBACK=1
```

## Alternative plus radicale

Si le crash réapparaît avec une autre version du pilote ou de Longshot, vous pouvez désactiver tous les mesh shaders natifs en remplaçant le réglage par :

```text
RX_VK_MESH_SHADERS=compute
```

Cette option est plus générale : elle peut omettre certains draws. Commencez donc par `RX_VK_TASK_MESH_FALLBACK=1` et ne passez à cette alternative que si le problème persiste.
