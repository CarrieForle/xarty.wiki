# Introduction

There are 2 [AHK (AutoHotKey)](https://www.autohotkey.com) versions available.

- `Xarty.ahk`
- `Xarty-extend.ahk`

The difference between them is `Xarty-extend.ahk` has [**extend layer**](https://dreymar.colemak.org/layers-extend.html) and [**compose**](https://dreymar.colemak.org/layers-main.html#sequences) features, while `Xarty.ahk` is plainly remapping, which is [a lot simpler](https://github.com/CarrieForle/xarty/blob/main/layout/ahk/Xarty.ahk). There isn't too much for `Xarty.ahk`. Everything works like what you expect how a typical keyboard to work. For reference, You may refer to [the official AHK documentation](https://www.autohotkey.com/docs/v2/misc/Remap.htm), it recorded more technical and specific details of the remapping.

# `Xarty-extend.ahk`

There is, however, **a lot** to say about `Xarty-extend.ahk`. **That's actually why I wrote this Wiki in the first place.** The goal is to tell **what you should expect** when you are using this version of the layout, without having to learn AHK and [going through the rather awful spaghetti source code](https://github.com/CarrieForle/xarty/blob/main/layout/ahk/Xarty-with-extend.ahk).

# Features

`Xarty-extend.ahk` supports 3 extend layers and compose feature. You cannot customize the extend layers, but you can write your own text to compose with `compose.ini`, which will be automatically generated on the first run or when `compose.ini` is not found in the working folder. Refer [here]() for the specification about `compose.ini`.

## Extend layers

**The extend key** is `CapsLock`. When you press the extend key, the first extend layer will be activated. When you release the extend key, the extend layer will be deactivated and go back to the normal status of Xarty layout. `Shift` and `Ctrl` is for the second and the third extend layer respectively. However, you do not just press `Shift` or `Ctrl` to activate the dedicated extend layer. You have to combine with the extend key (`CapsLock`) in order to activate. After activation, you can optionally released `Shift` (for the second layer) or `Ctrl` (for the third layer). The extend layer is stay activated as long as the extend key is stay pressed. If you press the extend key, `Shift`, `Ctrl` at the same time, the first extend layer is activated.<br>
<br>
In a nutshell, you activate the extend layers with the extend key, optionally combined with either `Shift` or `Ctrl` or to activate different extend layers. Extend layers are stay active so long as the extend key is pressed. `Shift` and `Ctrl` are not required. You deactivate the extend layers when the extend key is released. Pressing extend layer combined with both `Shift` and `Ctrl` is as same as pressing it alone, activating the first extend layer.

## Compose

**The compose key** is the right Windows key