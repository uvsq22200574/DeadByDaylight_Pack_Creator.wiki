Welcome to the DBD_Pack_Creator wiki!

# What is it
It's a CLI program that will allow you to keep a neat database of layers to apply to your icons. This is very useful when rarities or icons change. Also, it's mostly a personnal project with no real intention of being perfect. Things are bound to change with potential new updates.

# How to use
1. You will need to provide the base icons yourself in a folder called `SourcePack`
2. Your layers should be in the `Rarities` folder.
3. If you need to compile yourself the layer applier, a compile.sh file is provided and is meant for Linux, you would need to install Rust for Windows and then run the building command `cargo build release`. Then find the binaries not in the `Binaries` folder but in `./target/release`.
4. After compiling the binary or downloading it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, run the python script to generate the database `elements_layering.json`, or download it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, then the binary to apply the layers. A basic database containing the rarities of almost all elements is provided.
5. Your pack will be available in `OutputPack`

# Structure
For Rarities here are the supported files (perks and powers will be added later)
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

Temporarely, here's the structure you should have:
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

# How it works

* The python script will read every folder and their files to create a JSON database, in which you can place the name of layers to apply. If one already existed, it will keep the existing data. If changes were detected, you will be notified.
* The base icon will always be at the top. Layers are applied from left to right.