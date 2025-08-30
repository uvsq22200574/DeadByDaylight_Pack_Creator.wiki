Welcome to the DBD_Pack_Creator wiki!

# What is this project about
It's a CLI program that will allow you to keep a neat database of layers to apply to your icons. This is very useful when rarities or icons change. Also, it's mostly a personal project with no real intention of being perfect. Things are bound to change with potential new updates. For transparency reasons, I decided to disclose that AI was used.

# How to use
1. You will need to provide the base icons yourself in a folder called `SourcePack`
2. Your layers should be in the `Rarities` folder.
3. If you need to compile the layer applier yourself, a `compile.sh` file is provided (Linux). For Windows, install Rust and run `cargo build --release`. Then find the binaries in `./target/release`.
4. After compiling the binary or downloading it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, run the Python script to generate `elements_layering.json` or download it from Releases, then run the binary to apply the layers. A basic database containing most element rarities is provided.
5. Your pack will be available in `OutputPack`.
6. If you need to change the database, it's not necessary to include the files' extension, since everything is a png. The name of layers are simply the filename for their category.

# Structure
For Rarities, here are the supported files (perks and powers will be added later):

```text
Rarities/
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

Temporarily, here's the structure you should have:
.
├── binaries
├── Cargo.lock
├── Cargo.toml
├── compile.sh
├── elements_layering.json
├── get_elements_layering.py
├── LICENSE
├── Output_Pack
├── Rarities
├── README.md
├── SourcePack
├── src
├── [Your Binary file]
└── target
