## Setting up the project
### 1. Install Microsoft C/C++ and ESP-IDF extensions in VS Code
It is possible to use clangd instead of Microsoft C/C++ , but using it with C++ files requires additional configuration, described [here](#using-clangd)

If you want to separate the installation from your VS Code config, create a new VS Code profile.

### 2. Configure ESP-IDF  
After installing the ESP-IDF extension a popup shoud appear:  
<img width="447" height="125" alt="Screenshot_20251218_151556" src="https://github.com/user-attachments/assets/b9fc2c57-0d5e-4654-b0c8-be3999f0b7b7" />  
Click **Open Setup wizard**.

I recommend using the **EXPRESS** setup mode:  
<img width="769" height="627" alt="Screenshot_20251217_180335" src="https://github.com/user-attachments/assets/be142676-3a16-45c1-9d62-396875cd5a54" />

However, if you want to configure all tools manually or if you have an existing ESP-IDF installation (version 5.5.1), you can use **ADVANCED** or **USE EXISTING SETUP**.

Then, select the ESP-IDF v.5.5.1:  
<img width="322" height="139" alt="Screenshot_20251217_180427" src="https://github.com/user-attachments/assets/68a65358-8cc2-4ddf-940e-4a822fa8b340" />

On the bottom, provide a valid Python path.

On the next screen click **Download Tools**:  
<img width="583" height="429" alt="image" src="https://github.com/user-attachments/assets/16a0541f-fb35-4ff5-ab86-f0083acc30ea" />

### 3. Import the project
After the installation process finishes, the ESP-IDF Welcome screen appears.  
To use editor auto-completion in the IDE, the project must me imported.
It involves copying the files to another location and generating *.vscode* directory.
Click *Import project*:  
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

### 4. Configure the project
IDE files are now generated.

You have now two options:  
* You can now open the folder previously chosen for the project creation in VS Code (in my case, its *Programming/tmp/boards*).  
* If you want to use git version control and modify the project inside our repository, you can now move the contents of the temporary *boards* folder back into the repository *boards* folder, replacing or skipping existing files.
In my case it is done with the command:  
```cp -n -r Programming/tmp/boards Programming/cosmorocket/boards```

After opening the imported project folder in VS Code, click at the *esp32* button at the bottom of the screen:  
<img width="93" height="30" alt="Screenshot_20251217_223845" src="https://github.com/user-attachments/assets/aaa84edf-a66a-4ea1-b655-c2737a888792" />

Select the chip: ESP32s3 (via builtin USB-JTAG).  
Connect the board to your PC.
Using the button to the left you can choose the USB port to which the board is connected.

You can now build the project and debug it using F5 button.
The editor auto-completion won't work until you restart VS Code.

## Using clangd
1. Install clangd VS Code extension and remove Microsoft C/C++ extension

2. After building the project, open .vscode/settings.json. Search for "gcc" string and replace "gcc" with "\*" (the end should be _xtensa-esp32s3-elf-*_).

3. Restart VS Code

Clang-tidy should work out of the box.
