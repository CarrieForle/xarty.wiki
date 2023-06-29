- [PKL (Portable Keyboard Layout)](#PKL) [(?)](https://github.com/Portable-Keyboard-Layout/Portable-Keyboard-Layout)
- [EPKL (EPiKaL PKL)](#EPKL) [(?)](https://github.com/DreymaR/BigBagKbdTrixPKL)
- [AHK (AutoHotKey)](#AHK) [(?)](https://www.autohotkey.com)

# PKL

**This section will help you install the layout on [PKL (Portable Keyboard Layout)](https://github.com/Portable-Keyboard-Layout/Portable-Keyboard-Layout)**

Download the latest release of [pkl.zip](https://github.com/CarrieForle/xarty/releases/latest/download/pkl.zip) and unzip it.<br>
Drag `Xarty` in `pkl` to `{where you installed PKL}/layouts`.<br>
<br>
If done correctly, your `PKL` structure should look like this:

```
PKL/
├── ...
├── pkl.ini
├── pkl.exe
└── layouts/
    ├── ...
    └── Xarty/
        └── ...
```

Go back to the parent folder and open `pkl.ini`. Change the layout to `Xarty` (`layout = Xarty`).<br>
Start `pkl.exe` and you can start using the layout.

# EPKL

**This section will help you install the layout on [EPKL (EPiKaL PKL)](https://github.com/DreymaR/BigBagKbdTrixPKL)**

Download the latest release of [epkl.zip](https://github.com/CarrieForle/xarty/releases/latest/download/epkl.zip) and unzip it.<br>
Drag `Xarty` in `epkl` to `{where you installed EPKL}/Layouts`.<br>
<br>
If done correctly, your `EPKL` structure should look like this:

```
EPKL/
├── ...
├── EPKL.exe
└── Layouts/
    ├── ...
    └── Xarty/
        └── ...
```

Go back to the parent folder and start `EPKL.exe`.<br>
Go to the system tray > EPKL > Layout/Settings, or press the shortcut to open EPKL settings dialog (The default is `Ctrl+Shift+6`)
![Screenshot for system tray](https://github.com/CarrieForle/xarty/assets/53133715/d24d8ad4-e266-4951-bbec-b2449cc1a249)

Configure the settings to the following and click `Submit Layout Choice`. Confirm all the dialogs afterwards.
![Screenshot for EPKL configuration settings. Main layout: Xarty, Layout type: VK, Keyboard type: ANSI, Variant/Locale if any: <none>, Mods if any: <none>. Leave the two text input bars beneath just they are](https://github.com/CarrieForle/xarty/assets/53133715/ea55a515-5dc6-45a0-967f-e8e038014c3a)
EPKL will be automatically restarted and you can start using the layout.

# AHK (AutoHotKey)

**This section will help you run the layout with [AHK (AutoHotKey)](https://www.autohotkey.com)**

\***`Xarty-extend.ahk` requires having AutoHotKey's version greater than v2. `Xarty.ahk` does not.**\*<br>
Download the latest release of either version of the [AHK script for the layout](https://github.com/CarrieForle/xarty/releases/latest/download/ahk.zip) and unzip it. You will see 2 scripts, both of which implements the layout. Run either of them and you can start using the layout.