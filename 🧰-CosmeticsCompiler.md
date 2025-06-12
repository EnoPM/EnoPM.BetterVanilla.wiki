# CosmeticsCompiler – Getting started
 **CosmeticsCompiler** is a command-line tool designed to streamline the creation and packaging of custom cosmetics for Among Us. It enables mod developers to preprocess and bundle custom cosmetic components (like hats and visors) into optimized, compressed binary files that can be loaded at runtime by the **CosmeticsPlugin**.

## 🔍 What It Does

### Cosmetic spritesheet generation
It takes individual image files representing various cosmetic components (e.g., walking animations, flip views, climb
views) and compiles them into a spritesheet JSON map. This map describes how the different frames and resources are
structured and can be reused by other tools or directly by the CosmeticsCompiler bundler.

[_Discover **cosmetic spritesheet generation**_](#cosmetic-spritesheet-generation-1)


***

### Cosmetics bundle compilation
It collects one or more cosmetic definition files (spritesheet maps) and all their associated image files, then packages
them into a single compressed binary bundle. This bundle is optimized for runtime usage and can be loaded by the **CosmeticsPlugin** to display custom hats, visors and nameplates in the game.

[_Discover **Cosmetics bundle compilation**_](#cosmetics-spritbundleesheet-compilation-1)

***

# Cosmetic spritesheet generation

It takes individual image files representing various cosmetic components (e.g., walking animations, flip views, climb
views) and compiles them into a spritesheet JSON map. This map describes how the different frames and resources are
structured and can be reused by other tools or directly by the CosmeticsCompiler bundler.

## 🖼️ Spritesheet types
- [x] [Hat](#hats)
- [x] [Visor](#visors)
- [x] [Nameplate](#nameplates)
- [ ] Skin
- [ ] Pet

# Hats
## 🎩 Hat spritesheet
### ⌨️ Command: `create-hat-spritesheet`
> This command compiles hat components into a PNG spritesheet and a JSON definition file that maps all animations and
> views.

### 💻 Usage:
```shell
CosmeticsCompiler.exe create-hat-spritesheet \
  --name "My custom hat" \
  --author "My author name" \
  --main-resource "path/to/main.png" \
  --flip-resource "path/to/flip.png" \
  --back-resource "path/to/back.png" \
  --back-flip-resource "path/to/back_flip.png" \
  --climb-resource "path/to/climb.png" \
  --front-animation-frames "path/to/frame1.png" "path/to/frame2.png" \
  --back-animation-frames "path/to/frame1.png" "path/to/frame2.png" \
  --bounce \
  --adaptive \
  --no-visors \
  --output "path/to/output/directory"
```

### 🛠️ Options:

| Required | Option                     | Type             | Description                                                                  |
|----------|----------------------------|------------------|------------------------------------------------------------------------------|
| Yes      | `--main-resource`          | Path to PNG file | Main front-facing sprite                                                     |
| Yes      | `--name` `-n`              | string           | Hat name                                                                     |
| Yes      | `--output` `-o`            | Directory path   | Directory in which will be output `[name].png` and `[name].spritesheet.json` |
| No       | `--author`                 | string           | Name of the author of the hat                                                |
| No       | `--adaptive`               | boolean          | Whether the hat matches the player's colors                                  |
| No       | `--bounce`                 | boolean          | Whether the hat should bounce                                                |
| No       | `--no-visors`              | boolean          | Whether the hat is incompatible with visors                                  |
| No       | `--flip-resource`          | Path to PNG file | Flipped front sprite                                                         |
| No       | `--back-resource`          | Path to PNG file | Rear view of the hat                                                         |
| No       | `--climb-resource`         | Path to PNG file | Hat sprite used while climbing                                               |
| No       | `--front-animation-frames` | Path to PNG file | List of main animation frame sprites                                         |
| No       | `--back-animation-frames`  | Path to PNG file | List of rear animation frame sprites                                         |

# Visors
## 🕶️ Visor spritesheet
### ⌨️ Command: `create-visor-spritesheet`
> This command compiles visor components into a PNG spritesheet and a JSON definition file that maps all animations and
> views.

### 💻 Usage:
```shell
CosmeticsCompiler.exe create-visor-spritesheet \
  --name "My custom visor" \
  --author "My author name" \
  --main-resource "path/to/main.png" \
  --left-resource "path/to/left.png" \
  --climb-resource "path/to/climb.png" \
  --floor-resource "path/to/floor.png" \
  --adaptive \
  --behind-hat \
  --output "path/to/output/directory"
```

### 🛠️ Options:

| Required | Option                     | Type             | Description                                                                  |
|----------|----------------------------|------------------|------------------------------------------------------------------------------|
| Yes      | `--main-resource`          | Path to PNG file | Main front-facing sprite                                                     |
| Yes      | `--name` `-n`              | string           | Visor name                                                                   |
| Yes      | `--output` `-o`            | Directory path   | Directory in which will be output `[name].png` and `[name].spritesheet.json` |
| No       | `--author`                 | string           | Name of the author of the hat                                                |
| No       | `--adaptive`               | boolean          | Whether the visor matches the player's colors                                |
| No       | `--behind-hat`             | boolean          | Whether the visor is rendered behind the player's hat                        |
| No       | `--flip-resource`          | Path to PNG file | Flipped front sprite                                                         |
| No       | `--back-resource`          | Path to PNG file | Rear view of the visor                                                       |
| No       | `--climb-resource`         | Path to PNG file | Hat sprite used while climbing                                               |
| No       | `--front-animation-frames` | Path to PNG file | List of main animation frame sprites                                         |
| No       | `--back-animation-frames`  | Path to PNG file | List of rear animation frame sprites                                         |

# Nameplates
## 🪧 Nameplate spritesheet
### ⌨️ Command: `create-nameplate-spritesheet`
> This command compiles nameplate components into a PNG spritesheet and a JSON definition file that maps all animations and
> views.

### 💻 Usage:
```shell
CosmeticsCompiler.exe create-nameplate-spritesheet \
  --name "My custom nameplate" \
  --author "My author name" \
  --main-resource "path/to/main.png" \
  --adaptive \
  --output "path/to/output/directory"
```

### 🛠️ Options:

| Required | Option                     | Type             | Description                                                                  |
|----------|----------------------------|------------------|------------------------------------------------------------------------------|
| Yes      | `--main-resource`          | Path to PNG file | Main front-facing sprite                                                     |
| Yes      | `--name` `-n`              | string           | Nameplate name                                                               |
| Yes      | `--output` `-o`            | Directory path   | Directory in which will be output `[name].png` and `[name].spritesheet.json` |
| No       | `--author`                 | string           | Name of the author of the nameplate                                          |
| No       | `--adaptive`               | boolean          | Whether the nameplate matches the player's colors                            |

***

# Cosmetics bundle generation

It collects one or more cosmetic definition files (spritesheet maps) and all their associated image files, then packages
them into a single compressed binary bundle. This bundle is optimized for runtime usage and can be loaded by the *
*CosmeticsPlugin** to display custom hats and visors in the game.

### ⌨️ Command: `bundle`
> This command compiles hat components into a PNG spritesheet and a JSON definition file that maps all animations and views.

### 💻 Usage:
```shell
CosmeticsCompiler.exe bundle \
  --output "path/to/bundle.cosmetics" \
  --compression \
  --hats "path/to/hat1.json" "path/to/hat2.json" \
  --visors "path/to/visor1.json" "path/to/visor2.json" \
  --nameplates "path/to/nameplate1.json" "path/to/nameplate2.json"
```

### 🛠️ Options:

| Required | Option          | Type                          | Description                                |
|----------|-----------------|-------------------------------|--------------------------------------------|
| Yes      | `--output` `-o` | File path                     | Output bundle file path                    |
| No       | `--compression` | boolean                       | If set, compresses the bundle using Brotli |
| No       | `--hats`        | Path to JSON spritesheet file | Paths to hat JSON spritesheet              |
| No       | `--visors`      | Path to JSON spritesheet file | Paths to visor JSON spritesheet            |
| No       | `--nameplates`  | Path to JSON spritesheet file | Paths to nameplate JSON spritesheet        |
