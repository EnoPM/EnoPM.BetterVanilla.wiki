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