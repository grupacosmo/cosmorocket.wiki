## Setting up the project
### 1. Install Microsoft C/C++ and ESP-IDF extensions in VS Code
It is possible to use clangd instead of Microsoft C/C++ , using it requires additional configuration, described [here](#using-clangd)

If you want to separate the installation from your VS Code config, create a new VS Code profile.

### 2. Configure ESP-IDF  
After installing the ESP-IDF extension press **View -> Command Palette...** and search for "ESP-IDF: Open Get Started Walkthrough"

If using Linux, make sure you have all prerequisites installed and that you have a recently updated distro - Debian Trixie or newer, tested and working on Arch Linux)

Click **ESP-IDF: Open ESP-IDF Installation Manager**  
<img width="323" height="188" alt="Screenshot_20260219_111148" src="https://github.com/user-attachments/assets/1b57d30d-fe90-48ef-adcf-794a7713094a" />

The EIM window should open. Select **Start installation**:  
<img width="349" height="369" alt="Screenshot_20260219_111417" src="https://github.com/user-attachments/assets/59dfdb62-704d-4923-aaa4-1cee9a9c11d6" />

Then click **Start Easy installation** and then **Start installation**.

### 3. Open the project
After the installation process finishes, open the *boards* folder inside the project repo with VS Code.

When asked for ESP-IDF version, select the installed version.

Click at the *esp32* button at the bottom of the screen:  
<img width="93" height="30" alt="Screenshot_20251217_223845" src="https://github.com/user-attachments/assets/aaa84edf-a66a-4ea1-b655-c2737a888792" />

Select the chip: ESP32s3 (via builtin USB-JTAG).  
Connect the board to your PC.
Using the button to the left you can choose the USB port to which the board is connected.

You can now build the project and debug it using F5 button.
The editor auto-completion won't work until you restart VS Code.

## Using clangd
1. Install clangd VS Code extension and remove Microsoft C/C++ extension

2. After building the project, open **View -> Command Palette...** and search for **ESP-IDF: Configure project for ESP-Clang**

3. Restart VS Code

Clang-tidy should work out of the box.
