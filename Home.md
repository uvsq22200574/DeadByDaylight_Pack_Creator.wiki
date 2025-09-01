Welcome to the DBD_Pack_Creator wiki!

# What is this project about
It's a binary program that will allow you to keep a neat database of layers to apply to your icons. This is very useful when rarities or icons change. Also, it's mostly a personal project with no real intention of being perfect. Things are bound to change with potential new updates. For transparency reasons, I decided to disclose that AI was used.

# How to use
1. You will need to provide the base icons yourself in a folder called `SourcePack`
2. Your layers should be in the folder defined in the `settings.json` file. The keys are the icons folder and the value is the layers folder's path.
3. If you need to compile the layer applier yourself, a `compile.sh` file is provided (Linux). For Windows, install Rust and run `cargo build --release`. Then find the binaries in `./target/release`.
4. After compiling the binary or downloading it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, run the Python script to generate `elements_layering.json` or download it from Releases, then run the binary to apply the layers. A basic database containing most element rarities/layers as an example is provided as well as the settings file. You can apply colors to grayscale images by appending to the layer name a hex color like so `iridescent#FF0000`, as an example here is what a definition looks like `"Limited/iconItems_LimitedVecnaHand": ["limited","template#75003d","limited_bezel_template#bb0061"],`.
5. Your fused icons will be available in `Output_Pack`.
6. If you need to change the database, it's not necessary to include the files' extension, since everything is a png. The name of layers are simply the filename for their category.
7. ~It's important to note that as of now, paths are hardcoded, so layers can only be found in folders like addons_items_powers,offerings,perks. If you wish to add more, you can just change the code (it's not that obscure I promise).~ I lied...it was obscure

# Structure
Here's the structure you should have:

```text
.
├── Cargo.lock
├── Cargo.toml
├── compile.sh
├── elements_layering.json
├── settings.json
├── get_elements_layering.py
├── LICENSE
├── Output_Pack -> The result folder
├── Layers
├── README.md
├── SourcePack -> Where you should place the contents of the Icons folder
├── src
├── [Your Binary file]
└── target (for manual building)
