
To install WSL (Windows Subsystem for Linux) on Windows, follow these step-by-step instructions:

1. Check Windows Version Compatibility:
   - Ensure you are running a compatible version of Windows 10 or Windows 11. WSL 2 requires Windows 10 version 1903 (build 18362) or higher, or any version of Windows 11.

2. Enable WSL Feature:
   - Open PowerShell as Administrator. Right-click on the Start Menu and select "Windows PowerShell (Admin)".
   - Run the following command to enable the WSL feature:
     ```
     dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
     ```

3. Enable Virtual Machine Feature (WSL 2 only):
   - If you want to use WSL 2, you need to enable the Virtual Machine Platform feature:
     ```
     dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
     ```
   - Restart your computer to complete the installation of WSL and the Virtual Machine Platform.

4. Set WSL Version (Optional, for WSL 2):
   - After rebooting, set WSL 2 as your default version. Open PowerShell as Administrator again and run:
     ```
     wsl --set-default-version 2
     ```

5. Install a Linux Distribution from Microsoft Store:
   - Open the Microsoft Store from the Start menu.
   - Search for your preferred Linux distribution (e.g., Ubuntu, Debian, Fedora).
   - Click on the distribution and then click "Install". The installation might take a few minutes.

6. Set Up Linux Distribution:
   - Once installed, launch the distribution (e.g., Ubuntu) from the Start menu.
   - The first time you launch, it will set up the distribution environment, which includes creating a user account and setting up the filesystem.

7. Install and Configure:
   - Follow the prompts to create a new user and password for your Linux distribution.
   - Update your package list and packages using the package manager (`apt`, `yum`, etc.) specific to your Linux distribution.

8. Start Using WSL:
   - Once set up, you can access and use your Linux distribution from the command line or by installing a graphical interface like X Server if needed.

9. Optional: Install Windows Terminal (Recommended):
   - Install Windows Terminal from the Microsoft Store for a better terminal experience with multiple tabs and customization options.

That's it! You've successfully installed WSL on your Windows system. Now you can enjoy a Linux shell environment directly within Windows.