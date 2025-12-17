## Setting up the project
### 1. Install Microsoft C/C++ and ESP-IDF extensions in VS Code
It is possible to use clangd instead of Microsoft C/C++ , but using it with C++ files requires additional configuration, described [here](#using-clangd)

### 2. Configure ESP-IDF  
After installing the ESP-IDF extension, click *Configure extension*. Choose the **EXPRESS** setup mode:  
<img width="769" height="627" alt="Screenshot_20251217_180335" src="https://github.com/user-attachments/assets/be142676-3a16-45c1-9d62-396875cd5a54" />

Then, select the ESP-IDF v.5.5.1:

![version-select](https://i.ibb.co/N532ZzZ/Screenshot-20251217-180427.png)
### 3. Import the project
After the installation process finishes, the ESP-IDF Welcome screen appears. Click *Import project*:  
<img width="304" height="647" alt="Screenshot_20251217_213243" src="https://github.com/user-attachments/assets/3df039ef-6bba-4e10-91ff-2f01525b4acd" />

Choose the *boards* folder of the cosmorocket repository:  
<img width="486" height="129" alt="Screenshot_20251217_204403" src="https://github.com/user-attachments/assets/81f89307-277d-4a9d-8e25-973d0e08ccfd" />

At the top of the window, a prompt will appear:  
<img width="649" height="100" alt="Screenshot_20251217_205231" src="https://github.com/user-attachments/assets/908f546c-70d1-4ee2-af52-9226067f33f2" />

Click *Choose a container directory...* and select the directory on your system where you would like to create the project:  
<img width="529" height="118" alt="Screenshot_20251217_205447" src="https://github.com/user-attachments/assets/6c929b9b-16a4-4c8a-9ac1-08080b24dc4b" />

When asked for the name of the project, write *boards*:  
<img width="639" height="83" alt="Screenshot_20251217_205537" src="https://github.com/user-attachments/assets/8a6a0ed3-fe96-48d7-b69e-b9a21fbc60a4" />

Press Enter.

### 4. Configuring the project
IDE files are now generated. If you want to use git version control and modify the project inside our repository, you can now move the *.vscode* folder back to the repo folder and open the project there.

Open the project folder (*boards*) with VS Code. Click at the *esp32* button at the bottom of the screen:  
<img width="93" height="30" alt="Screenshot_20251217_223845" src="https://github.com/user-attachments/assets/aaa84edf-a66a-4ea1-b655-c2737a888792" />

Select the chip: ESP32s3 (via builtin USB-JTAG).  
Connect the board to your PC. Using the button to the left you can choose the USB port to which the board is connected.

You can now build the project and debug it using F5 button. The editor auto-completion won't work until you restart VS Code.

## Using clangd
After building the project with clangd installed (and Microsoft IntelliSense disabled), open .vscode/settings.json. Search for "gcc" string and replace "gcc" with "\*" (the end should be _xtensa-esp32s3-elf-*_).

Clang-tidy should work out of the box.
