Welcome to the DBD_Pack_Creator wiki!

# How to use
1. You will need to provide the base icons yourself in a folder called `SourcePack`
2. Your layers should be in the `Rarities` folder.
3. Altough a compile.sh file is provided and is meant for Linux, you would need to install Rust for Windows to run the building command `cargo build release`. You would then find the binaries not in the `Binaries` folder but in `./target/release`.
4. After compiling the binary, run the python script to generate the database then the binary to apply the layers. A basic database containing the rarities of almost all elements is provided.
5. Your pack will be available in `OutputPack`

# How it works
The python script will read every folder and their files to create a JSON database, in which you can place the name of layers to apply. The base icon will always be at the top. Layers are applied from left to right.

### /!\ Things are bound to change