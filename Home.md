Welcome to the DBD_Pack_Creator wiki!

# What is this project about
It's a Rust program that will allow you to keep a neat database of layers to apply to your icons. This is very useful when rarities or icons change. Also, it's mostly a personal project with no real intention of being perfect. Things are bound to change with potential new updates. For transparency reasons, I decided to disclose that AI was used.

# How to use
1. You will need to provide the base icons yourself in a folder, the default is `./Source_Pack` and can be changed. The program will stop if it can't find the folder.
2. Your layers should be in the folder defined in the `settings.json` file. The keys are the game icons folder and the value is the layers folder's path.
3. If you need to compile the layer applier yourself, a `compile.sh` file is provided (Linux only). For Windows, install Rust and run `cargo build --release`. Then find the binary in `./target/release`. It's recommended to set the build to `release` for performance.
4. After compiling the binary or downloading it from the [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) page, run the Python script to generate or update `elements_layering.json` or download it from [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases).
> **Note:** When updating, the Python script rebuilds `elements_layering.json` based on the *current folder contents*.  
> Any missing files will be removed from the JSON automatically, any existing entry will be kept as it was.
5. You can now run the binary to apply the layers.
> The [Releases](https://github.com/uvsq22200574/DBD_Pack_Creator/releases) version contains mostly factual rarities and layers, except for perks and powers, but it will always contain some specific to you data.
6. You can apply colors to grayscale images by appending to the layer name a hex color like so `iridescent#FF0000`, as an example here is what a definition looks like
```json
{
  "Limited/iconItems_LimitedVecnaHand": ["limited","template#75003d","limited_bezel_template#bb0061"],
}
```
7. Your fused icons will be available in `Output_Pack` by default or if an incompatible path is found, or to the output path if set in `settings.json`.
8. If you need to change the database, it's not necessary to include the files' extension, since everything is a png. The name of layers are simply the filename for their category.
9. Paths can be defined on Linux systems using `~/`, for instance if you want to output the icons in the game files directly, set the setting to
```json
{
  "output_path": "~/.steam/debian-installation/steamapps/common/Dead by Daylight/DeadByDaylight/Content/UI/Icons/",
  "input_path": ""
}
```
10. As of 2026/01/06, the game fails to use custom power icons in-game for new or reworked killers. See this [link](https://www.reddit.com/r/deadbydaylight/comments/1jxhrn2/reworked_new_killer_power_icons_are_unable_to_be/) for further details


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
├── Output_Pack -> The default result folder
├── Layers
├── README.md
├── Source_Pack -> Where you should place the contents of the Icons folder, can be elsewhere
├── src
├── [Your Binary file]
└── target (for manual building)
