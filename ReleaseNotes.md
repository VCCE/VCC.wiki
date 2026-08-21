<h2 align="center">Vcc Change Log</h2>

- VCC v2.1.9.3  Aug/2026
    - Add no-UAC-access manifest to project to eliminate Windows Defender trojan flagging.
    - Correct CC flags display order in Processor State window.
    - Improve Cartridge Menu - E. Jaquay
    - Rework cartridge API. This breaks old DLL compatibility and forces the use of
      v2.1.9.3 cartridge DLLs. C. Simpson, E. Jaquay
    - Corrected GIME register reads
    - Reduce VCC crashes when DLLs are loaded/unloaded - E. Jaquay
    - Dungeons of Daggorath audio and video fixes - Craig Alsop
    - SDC updates. Enable bank writes, disk file create, disk file
      rename, delete disk, create directory, mount directory, simulated
      floppy reads (contras), SDK disk support, and next disk control dialog.
    - New MPI config moves slot inserts to config menu.
    - Correct 6809 TFR/EXG - C. Simpson
    - Use static library for common code to reduce duplication and improve consistency.
    - Extensive code cleanups to modern standards - C. Simpson
    - Convert all sources from C to C++ version 17
    - Enforce MPI port isolation (checkbox removed). Note: Disabling isolation is no longer required because Becker port functionality has been added to fD502.dll.
    - Improvements to Cartridge Menu code.
    - Many bug fixes.

- VCC v2.1.9.2 Jun/2025
    - Improved interupt handling - C.Allsop
    - Fix cassette counter - C.Allsop
    - Faster cassette loading - C.Allsop
    - Support for multiple cassette tape formates - C.Allsop
    - Enable MPI port isolation for Coco disk ports with config checkbox
    - Screen size and position control Conflg/Display check box - C.Allsop
    - NTSC 5bit color simulation - C.Allsop
    - Support FF98 bit 4 monochrome on composite - C.Allsop
    - Use OpenGL for graphics in default builds - C.Allsop
    - Ability to set external Coco3.rom path in config/CPU
    - Support for 'AUDIO ON' to hear cassette loading - C.Allsop
    - New Function Hot keys:
        - Key F12 list function keys
        - Key F10 bring up Cartridge Menu while in fullscreen
        - Shift key F5 hard reset
        - Shift key F6 flip artifacts
        - Shift key F7 hot key to swap joysticks
        - Shift key F8 toggle overclocking
        - Shift key F10 bring up Config Menu while in fullscreen
        - Shift key F11 toggle fullscreen status line
    - SDC simulator (SDC.dll)
    - Move Becker interface into floppy driver (FD502.dll)
    - CPU config checkbox to enable overclocking
    - Various other interface tweaks and bug fixes
    - Updates to UserGuide, new SDC guide

- VCC v2.1.9.1 Dec/2024
    - Gime timer enhancements to improve game sounds
    - Minor tweak to special char greek beta to match real Coco3
    - Debugger hotkey to toggle CPU tracking
    - Allow backslash paste from text
    - Use correct address from Coco3.rom for interrupt vectors - B.ONeill
    - Debugger Memory Display added dump of ROM and PAK memory
    - Debugger Disassembler easier entry of block/offset for NitrOS9 debugging.
    - Add export trace to file to Debugger Execution Trace
    - Floppy create new file now defaults to JVC
    - Moved Auto Start checkboxes from Configuration/Misc to Configuration/CPU
    - Various other minor interface tweaks and bug fixes
    - Updates to UserGuide, QuickStartGuide, and DisassemblerTurtorial

- VCC v2.1.9.0 Jul/2024
    - Switch to Visual Studio 2022 for release builds - EJJ.
    - Disassembler window breakpoints and step code when paused - EJJ.
    - Support for lwasm "BREAK" instruction (0x113E) - EJJ
    - Disassembler documentation
    - Support CR line endings when pasting text
    - Configuration menu changed from tabbed dialog to dropdown menu items - EJJ
    - Add swap joysticks configuration item.

- VCC v2.1.8.3 Jan/2024
    - Add web link in help menu to User Guide - EJJaquay 
    - Correct hdblba.rom and instructions for SuperIDE - Bill Pierce
    - Add Hard Disk config for disabling RTC - EJJaquay
    - Add instruction decode to Debugger Processor Window - EJJ
    - Add Disassembler Window - EJJ
    - Add command line auto paste option - EJJ
    - Fix blinking text in 40 and 80 col text mode - EJJ
    - User Guide updates - EJJ

- VCC v2.1.8.2 Nov/2023
    - Fixed 6309 TFM to inc/dec source register before write - James Rye
    - Convert ReleaseNotes (this) to markdown - EJJ
    - Corrected Debugger DP register display - EJJ
    - Added "Set PC" button to Debugger Processor Window - EJJ
    - Fix File Exit bug (acia.dll i/o threads hang) - EJJ
    - Convert user guide master (AKA "Welcome to VCC") to markdown - EJJ

- VCC v2.1.8.1 Oct/2023
    - Fix version numbering - EJJ
    - Make dialogs stay on top and all DLL dialogs close when Vcc does. - EJJ
    - Fix command line quick load bug - EJJ
    - Fix special character fonts for OS9/NitrOS9

- VCC v2.1.0.8 August/2023
    - Increase VSYNC IRQ delay so MAX-10 sees keystrokes.
    - Corrected some 6309 register instruction issues found by Wally Z.
    - Added RS232 Pak emulation (acia.dll) - EJ Jaquay
    - Added pause function - James Rye
    - Added execution trace feature to Vcc Debugger - Mike Rojas
    - Fixed PMODE 4 color - James Rye, Mike Rojas
    - Improved windows mouse cursor position when shown - Chet Simpson
    - Minor Bug fixes
    - Updated Manual - Bill Pierce

- VCC v2.1.0.7 Oct/2022
    - VCC Debugger - Mike Rajas
    - Updated manual - Bill Pierce & Mike Rojas

- VCC v2.1.0.6 Apr/2022
    - Added "Show Windows Mouse Pointer In VCC Screen" checkbox to the
     "Joystick" menu. Left unchecked, this will hide the Windows mouse
      pointer while the focus is in the VCC main screen. - EJ Jaquay
    - Several bug fixes in keymap editor - EJ Jaquay
    - Fixed a bug that could error copies from VHD 0 to VHD 1 - EJ Jaquay
    - Add RS & CocoMax3 Hirez interfaces (FINALLY!) - EJ Jaquay
    - Added feature to Hard Drive Insert mode to create a new VHD when
      specified name is not found - EJ Jaquay
    - Fixed a keyboard bug which was affecting the play of Tetris - EJ Jaquay
    - A few cosmetic changes to the \"Config\" menu - Bill Pierce & EJ Jaquay
    - Updated Manual - Bill Pierce

- VCC v2.1.0.5 Jan/2022
    - Changes made to the KeyMap Editor - EJ Jaquay
    - Minor bug fixes - VCC Development Team
    - Updated manual with many typos fixed - David Johnson, Bill Pierce & EJ Jaquay

- VCC v2.1.0d ???/2021
    - Fixed bug which cause certain RSDOS word processors (EliteWord,
      VIP Writer, etc.) to skip every other line of text. - James Rye
    - Eliminated the "Allow Resize" checkbox. You should always be able to
      resize. - Bill Pierce
    - Reset a few "default" valuses that had gotten changed. - Bill Pierce
    - Add a "Custom KeyMap Editor" for making custom keymaps. - EJ Jaquay
    - Mapped "BREAK" to "F12" (as well as "ESCAPE) to faciliate usin
      CTRL-BRK used by some games/applications. - Bill Pierce
    - Updated the Manual - Bill Pierce,EJ Jaquay

- VCC v2.1.0c Jan/2021
    - Added 2nd Hard Drive - EJ Jaquay
    - Fixed the ALT key problem - EJ Jaquay
    - Added F3 & F4 for decreasing/increasing CPU speed - Trey Tomes
    - Added "Remember Screen Size" to remember your custom screen size
      on each run - James Rye & Bill Pierce
    - Added the "Game Master Cart" (GMC) by John Linville - Chet Simpson
    - Fixed the border color bug - James Rye
    - Updated Manual - Bill Pierce

- VCC v2.1.0b Nov/2020
    - Added "Copy/Paste" Edit menu items for copying text from VCC screen
      and pasting text into VCC. - James Rye.
    - Improved Composite Palettes (not fixed, WIP). - James Rye.
    - Fixed "file paths" so that each type of file; vhd, dsk, cas, rom,
      dll, etc. has it's own pathlist" - James Rye.
    - Added "Flip Artifact Colors" to the config menu. - James Rye.
    - Added "Save Config" and "Load Config" to the "File" menu (previously
      disabled).- This allows custom .ini files for different
      configurations. - EJ Jaquay.
    - Also added the ability to load custom ".ini" files when running
      VCC from the command line - EJ Jaquay.
    - Updated manual - Bill Pierce

- VCC v2.1.0a Oct/2020
    - Fixed VCC "ini" file to save in "user/home/appdata" to avoid permissions
      problem in Win7-10. - James Rye
    - Fixed "Force Aspect" to actually work in all modes but full screen
      mode. - James Ross
    - Updated manual to reflect changes.- Bill Pierce

- VCC v2.0.1f Aug/2020
    - Improved PMODE artifact color scheme, - Peter Westburg

- VCC v2.0.1e Dec/2019
    - Reverted "exit bug" fix as it caused VCC to hang in full screen
      mode - Bill Pierce.

- VCC v2.0.1d Dec/2019
    - Added "\*.ccc" to the program pak extensions. "Exit bug" fixed.
      Several cosmetic changes - Bill Pierce.

- VCC v.2.0.1c Dec/2019
    - Completed 6309 opcodes that were missing or incorrect - Walter Zambotti.
    - Updated manual - Bill Pierce

- VCC v2.0.1b Feb/2016
    - Several "Edited" releases under same versions.
    - Some cosmetic changes to dialogs.
    - Minor syntax changes to achieve working build for VS2015 - Wes Gayle

- VCC v2.0.1a Jan/2016
    - Moved code to "MS Visual Studio 2015 Community" (No Release) - Gary Coulborne

- VCC v1.43 ??/2015
    - Move the "Boisy/Becker" port to a cartridge format to eliminate crashes
      (never released) - Aaron Wolfe, David Ladd

- VCC v1.43-beta ??/2012
    - Added support for the "Boisy/Becker" interface for DriveWire4
      (Binary Release Only) - Aaron Wolfe, David Ladd

- VCC v1.42c ??/2016
    - VCC source code released to "Open Source" by Joseph Forgeone.

- VCC v1.42 ??/2012
    - Source code acquired for VCC by Aaron Wolfe, David Ladd, & Bill Pierce
     (No Release)

- VCC v1.42 ??/????
    - Last known release from original author Joseph Forgeone

