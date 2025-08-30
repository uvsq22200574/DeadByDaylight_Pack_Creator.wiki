Welcome to the DBD_Pack_Creator wiki!

# What is this project about
It's a binary program that will allow you to keep a neat database of layers to apply to your icons. This is very useful when rarities or icons change. Also, it's mostly a personal project with no real intention of being perfect. Things are bound to change with potential new updates. For transparency reasons, I decided to disclose that AI was used.

# How to use
1. You will need to provide the base icons yourself in a folder called `SourcePack`
2. Your layers should be in the `Layers` folder.
3. If you need to compile the layer applier yourself, a `compile.sh` file is provided (Linux). For Windows, install Rust and run `cargo build --release`. Then find the binaries in `./target/release`.
4. After compiling the binary or downloading it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, run the Python script to generate `elements_layering.json` or download it from Releases, then run the binary to apply the layers. A basic database containing most element rarities as an example is provided. You can apply colors to grayscale images by appending to the layer name a hex color like `iridescent#FF0000`
5. Your fused icons will be available in `OutputPack`.
6. If you need to change the database, it's not necessary to include the files' extension, since everything is a png. The name of layers are simply the filename for their category.
7. It's important to note that as of now, paths are hardcoded, so layers can only be found in folders like `addons_items_powers`,`offerings`,`perks`. If you wish to add more, you can just change the code (it's not that obscure I promise).

# Structure
Here is a more visual documentation of the folder structure:

```text
Layers/
├── addons-items-powers
│   ├── anniversary.png
│   ├── blood_moon.png
│   ├── common.png
│   ├── deprecated.png
│   ├── event.png
│   ├── halloween.png
│   ├── iridescent.png
│   ├── limited.png
│   ├── rare.png
│   ├── uncommon.png
│   └── very_rare.png
├── offerings
│   ├── anniversary.png
│   ├── blood_moon.png
│   ├── common.png
│   ├── deprecated.png
│   ├── event.png
│   ├── halloween.png
│   ├── iridescent.png
│   ├── rare.png
│   ├── ring.png
│   ├── uncommon.png
│   └── very_rare.png

Here's the structure you should have:
.
├── binaries
├── Cargo.lock
├── Cargo.toml
├── compile.sh
├── elements_layering.json
├── get_elements_layering.py
├── LICENSE
├── Output_Pack
├── Layers
├── README.md
├── SourcePack
├── src
├── [Your Binary file]
└── target (for manual building)
