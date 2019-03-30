# Texture Atlas generator wiki


## Installation

Warning: This add-on is only tested with Blender 2.8 beta (blender-2.80-9105e1d08467-linux-glibc224-x86_64). Feel free to try out other versions :)

1. Download the latest release: [https://github.com/LuFlo/texture_atlas_generator/releases](https://github.com/LuFlo/texture_atlas_generator/releases)
2. Open Blender, go to Edit > Preferences > Add-ons
3. Click the "Install..." button in the top right corner
4. Choose the .zip file you have downloaded beforehand
5. Check the checkbox in order to enable the add-on. Don't forget to save your preferences.


## How to use the add-on

After installation you should find a new panel in the Properties > Texture Tab. Select an object with multiple materials assigned. The add-on looks for the "Principled BSDF" node in each material and picks the base-color in order to generate the Texture Atlas.

Be sure to unwrap your object before using the tool. After you select the object, you can change the image size and tile size settings. The image size should be big enough for the desired tile size. Click "Generate Texture Atlas". You will find a new image called "texture_atlas" in the UV-Editor. Now you can save or export the image to your favourite game engine :)
