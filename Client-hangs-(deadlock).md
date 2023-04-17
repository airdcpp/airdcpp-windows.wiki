AirDC++ is a heavily multithreaded application which may sometimes lead to threads blocking each others in, which is also called a deadlock.
This is not an actual crash and the client won't generate any log that can be attached to your bug report.

### Getting information from a frozen or hung client:
1. Download and extract [WinDbg-x64.zip](https://github.com/airdcpp/airdcpp-windows/files/11254851/WinDbg-x64.zip)
 (you can of course do step 1 before AirDC hangs, so you are ready when it happens the next time).
2. Open the newly extracted folder `WinDbg-x64` (don't extract it to `Program Files` or `Program Files (x86)` or any other path that is controlled by UAC).
3. Look up the file `windbg.exe` and run it as an **Administrator**.
4. When the program is running press `F6` (same as File / Attach to a Process).
5. To make it easier to find `AirDC.exe`, press `By Executable`.
6. Select `AirDC.exe` and press `OK`.
7. A window will open and on the line you need to write `~* kp` and press `<ENTER>`.
8. Wait a few seconds and you will see a lot of text showing up.
9. Press `CTRL+A` to select everything and then `CTRL+C` to copy it to the clipboard.
10. Run Notepad and paste the clipboard with `CTRL+V` and save the file with a suitable name (the output can be really long, so it is recommended that you save it to a file first).
11. To stop debugging, simple quit WinDbg.