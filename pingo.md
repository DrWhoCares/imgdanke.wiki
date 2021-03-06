### Installation Instructions:
There are two options for "installing" `pingo.exe`.
The fastest, and easiest method is to simply place it in the same location as imgdanke.exe, but another option is to add it to your PATH. I personally recommend adding it to your PATH so you can run pingo via the command line from anywhere on your computer.

#### Add pingo to the imgdanke install folder:
- **Step 1:** Download `pingo.exe` from [here](https://css-ig.net/pingo). [Direct download link](https://css-ig.net/bin/pingo-win64.zip).
- **Step 2:** Extract `pingo.exe` to the same location as imgdanke.exe.

#### Add pingo to your PATH:
- **Step 1:** Download `pingo.exe` from [here](https://css-ig.net/pingo). [Direct download link](https://css-ig.net/bin/pingo-win64.zip).
- **Step 2:** Create a folder somewhere to extract and keep pingo in. Personally, I use `C:\TOOLS`, which is just a folder I created on my root directory. Extract `pingo.exe` to this location and make sure you remember the path to it, you'll need it in a later step.
- **Step 3:** Click the Start Button on your taskbar (or the Windows key on your keyboard), and type `path`. The option `Edit System Environment Variables` should appear. Click it.
  - ![Edit System Environment Variables](https://user-images.githubusercontent.com/12800223/110211136-ce67d600-7e5a-11eb-9a70-0d53e3824556.png)
- **Step 4:** Click the `Environment Variables...` option.
  - ![Environment Variables](https://user-images.githubusercontent.com/12800223/110211183-0838dc80-7e5b-11eb-9524-a658ef8446dc.png)
- **Step 5:** At the top will be `User variables for {USER}` where `{USER}` is your computer's account name. Below is `System variables`. Either one will work, but you would likely want to use `System variables` if you have multiple user accounts.
  - Find the Variable named `Path` and select it. Then click the `Edit` button.
  - Click the `New` button and type or paste in the path to the folder that you extracted `pingo.exe` to.
  - Once you have it in, we want to move it to the beginning of the list, so make sure the new entry is selected and click `Move Up` until it's at the top.
- **Step 6:** Click `OK`, then `OK`, then `OK`, to close all of the windows.

Now you can continue on with the [Initial Setup](https://github.com/DrWhoCares/imgdanke/wiki/Initial-Setup) of imgdanke.

***

### How to Update pingo:
Simply download the new `pingo.exe` and replace your existing `pingo.exe` with the new one.