# CosmeticsCompiler – Command‐line Tool
 **CosmeticsCompiler** is a command-line tool designed to streamline the creation and packaging of custom cosmetics for Among Us. It enables mod developers to preprocess and bundle custom cosmetic components (like hats and visors) into optimized, compressed binary files that can be loaded at runtime by the **CosmeticsPlugin**.

## 🔍 What It Does

### Cosmetic spritesheet generation
It takes individual image files representing various cosmetic components (e.g., walking animations, flip views, climb
views) and compiles them into a spritesheet JSON map. This map describes how the different frames and resources are
structured and can be reused by other tools or directly by the CosmeticsCompiler bundler.

[_Discover **cosmetic spritesheet generation**_](🧰-CosmeticsCompiler-‐-Spritesheet)


***

### Cosmetics bundle compilation
It collects one or more cosmetic definition files (spritesheet maps) and all their associated image files, then packages
them into a single compressed binary bundle. This bundle is optimized for runtime usage and can be loaded by the **CosmeticsPlugin** to display custom hats, visors and nameplates in the game.

[_Discover **Cosmetics bundle compilation**_](🧰-CosmeticsCompiler-–-Bundle-compilation)