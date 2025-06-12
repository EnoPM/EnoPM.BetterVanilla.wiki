# 🧩 Tutoriel d'installation manuelle de BetterVanilla pour Among Us

## Étape 1 – Télécharger BepInEx
1. Rendez-vous sur le site officiel des builds de BepInEx : https://builds.bepinex.dev/projects/bepinex_be
2. Dans la liste des versions disponibles, téléchargez la dernière version de `BepInEx IL2CPP x86`.
> ⚠️ Assurez-vous de choisir la version IL2CPP x86 et non Mono ou une autre architecture.

## Étape 2 – Installer BepInEx
1. Une fois l’archive `.zip` téléchargée, extraire tout le contenu dans le répertoire du jeu Among Us.
> Par défaut, cela pourrait être un chemin du style : `C:\Program Files (x86)\Steam\steamapps\common\Among Us`
2. Après extraction, vous devriez voir de nouveaux fichiers et dossiers dans le dossier du jeu, notamment :
```
BepInEx\
dotnet\
doorstop_config.ini
winhttp.dll
```

## Étape 3 – Installer BetterVanilla
1. Télécharger le plugin BetterVanilla (fichier BetterVanilla.dll) depuis [la dernière release](https://github.com/EnoPM/EnoPM.BetterVanilla/releases/latest).
1. Ouvrez le dossier BepInEx\plugins situé dans le dossier du jeu : `Among Us\BepInEx\plugins\`.
2. Copiez le fichier BetterVanilla.dll téléchargé dans ce dossier.