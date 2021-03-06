### First Time Setup Instructions:
- **Step 1:** Download the latest imgdanke release [here](https://github.com/DrWhoCares/imgdanke/releases).
- **Step 2:** [Install ImageMagick](https://github.com/DrWhoCares/imgdanke/wiki/ImageMagick#installation-instructions).
- **Step 3:** [Download pingo](https://github.com/DrWhoCares/imgdanke/wiki/pingo#installation-instructions).
- **Step 4:** Run imgdanke.
- **Step 5:** Select a Source Folder Path, or drag a folder onto the Source Folder Path TextBox.
  - Alternatively, drag a file, or some files, onto the Files In Source Folder ListBox.
- **Step 6:** Select an Output Folder Path, or select the `Use Source Dir As Output Dir` option in the Preferences Menu.
- **Step 7:** (Optional) Set up your Output Settings via the Preferences Menu's `Output Settings...` option.
- **Step 8:** Select a Preset.
  - If your images are in grayscale:
    - If you care about preserving every detail, select 8bpp.
    - If you care about getting the smallest filesize, but still make it look like the original, select 4bpp.
      - **WARNING:** Do **NOT** select 4bpp if your grayscale images have gradients, or are very low quality (lots of jpg artifacts).
      - I **highly** suggest making a copy and comparing to the original before choosing to use 4bpp.
  - If your images are in color:
    - Most color images have a large amount of colors. Just use the No Preset option.
    - If you know what you're doing, you can use the 8bpp or 4bpp color presets.
      - Note that if you choose the magick color presets, you may need to manually select a dither type, otherwise you'll have a lot of banding.
- **Step 9:** Select the files you want to perform the operation on.
  - If the files you want to select are `.psd` files, ensure the `Include PSDs` CheckBox is selected. Note that the PSD file needs to have been saved with `Maximize Compatibility` turned on (the default) for this option to work.
- **Step 10:** Click `Start` and wait until it finishes.

### To Update ImageMagick:
- See the [ImageMagick wiki page](https://github.com/DrWhoCares/imgdanke/wiki/ImageMagick#how-to-update-imagemagick).

### To Update pingo:
- Replace `pingo.exe` with the latest version.

### To Update imgdanke:
- When prompted to update after starting up the program, click "Yes" and it will automatically install the new version.
- Otherwise you can manually update by replacing the files with the download link [here](https://github.com/DrWhoCares/imgdanke/releases).