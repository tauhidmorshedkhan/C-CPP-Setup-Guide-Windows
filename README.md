# Complete Guide: Setting Up VS Code with GCC (MSYS2) on Windows

## 1. Install Visual Studio Code

-   Download and run the latest VS Code installer from:
    <https://code.visualstudio.com/>
-   Follow the installation steps to complete the setup.

## 2. Install MSYS2

-   Download **MSYS2** from: <https://www.msys2.org/>
-   Run the installer and complete the setup.

## 3. Update MSYS2 System Packages

-   Open **MSYS2 UCRT64** from the Start Menu.

-   In the terminal, run:

    ``` bash
    pacman -Syu
    ```

-   Press **Enter** and wait for the update to complete.

-   Run the same command again:

    ``` bash
    pacman -Syu
    ```

-   Repeat this process until you see:

    ``` text
    there is nothing to do
    ```

This ensures all system packages are fully updated.

## 4. Install GCC Compiler

-   In **MSYS2 UCRT64**, run:

    ``` bash
    pacman -S --needed mingw-w64-ucrt-x86_64-gcc
    ```

-   This installs the GCC compiler (for both C and C++).

## 5. Verify GCC Installation

-   In the same terminal, run:

    ``` bash
    gcc --version
    ```

-   If installed correctly, you will see output similar to:

    ``` text
    gcc.exe (Rev1, Built by MSYS2 project) 16.1.0
    ```

-   This confirms GCC is successfully installed.

## 6. Add GCC to System PATH

-   Open **Windows Search** and type: *Edit the system environment
    variables*.

-   Click **Environment Variables**.

-   Under **System variables**, find and select **Path**, then click
    **Edit**.

-   Click **New** and add:

    ``` text
    C:\\msys64\\ucrt64\\bin
    ```

-   Click **OK → OK → Apply**.

## Optional: Install Code::Blocks

If you prefer to use **Code::Blocks** instead of VS Code, you can install it after setting up MSYS2 and GCC.

- Visit the [Code::Blocks Binary Releases page](https://www.codeblocks.org/downloads/binaries/).
- Download the **latest available version** of the Code::Blocks installer (choose the installer without bundled MinGW).
- Run the installer and proceed to the component selection screen.
- Under **Default install**, keep only the following components selected:
  - **Core files (required)**
  - **Lexer** (for syntax highlighting)
  - **Core Plugins** (for features such as compiler detection)
  - **Shortcuts** (for application shortcuts)
- Untick all other optional components and complete the installation.

**Note:** Since GCC is already installed through MSYS2, use the Code::Blocks installer without bundled MinGW. If Code::Blocks does not detect GCC automatically, configure its compiler settings to use the MSYS2 UCRT64 GCC installation.

## 7. Install Required Extensions in VS Code

-   Open **Visual Studio Code**.
-   Go to **Extensions** (left sidebar).
-   Install:
    -   **C/C++ Extension**
    -   **Code Runner**
    -   **CodeSnap**
    -   **Competitive Programming Helper (cph)**
    -   **Error Lens**
    -   **Material Icon Theme**

## 8. Run C/C++ Programs in VS Code

-   Open your C/C++ file.
-   Click the **Run (▶)** button in the top-right corner.
-   Select **Run Code**.

## 9. Configure VS Code Settings

-   Open the following folder in File Explorer:

    ``` text
    C:\Users\<Username>\AppData\Roaming\Code\User
    ```

-   Locate the `settings.json` file.

-   Open it using a text editor or VS Code.

-   Replace its existing contents with the provided `settings.json`
    configuration.

-   Save the file.

This configuration:

-   Customizes the VS Code interface by hiding the secondary sidebar and
    editor minimap.
-   Disables editor tips, Copilot CLI command integration, and built-in
    AI features.
-   Configures GCC from MSYS2 UCRT64 as the default C compiler.
-   Automatically saves files before Code Runner executes them.
-   Runs C programs in the integrated PowerShell terminal instead of the
    Output panel.
-   Hides Code Runner execution messages.
-   Clears previous terminal output before execution.
-   Uses the source file's directory as the working directory.
-   Clears the terminal screen before compiling and running C programs.
-   Compiles C programs using GCC with `-Wall`, `-Wextra`, and the C23
    standard.
-   Runs the compiled program only if compilation succeeds.
-   Configures PowerShell, Command Prompt, Git Bash, and MSYS2 Bash as
    available terminal profiles.
-   Automatically saves files after a short delay (1 ms).
-   Disables VS Code telemetry and automatic extension recommendations.

**Note:** - Replace `<Username>` with your actual Windows username. -
This configuration is designed for Windows with MSYS2 UCRT64, GCC, and
PowerShell. - Make sure the required extensions, including C/C++ and
Code Runner, are installed. - The GCC installation path must match your
MSYS2 installation directory.

## Final Result

*You now have a fully working setup to write and run C/C++ programs in
Visual Studio Code without manually using terminal commands.*
