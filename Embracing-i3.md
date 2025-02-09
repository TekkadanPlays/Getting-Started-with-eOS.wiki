<br>

# Embracing i3 (if it's your first time)

The default ```$mod``` key in eOS is the  /  / ⌘ key. You can launch [rofi](https://github.com/davatorium/rofi) with ```$mod + d``` to launch applications.

Some brief mentions:

- ```$mod + enter``` will quickly open a terminal.

- ```$mod + shift + spacebar``` will snap between tiled and windowed mode. This is especially useful.

- ```$mod + shift + [0-9]``` will quickly move applications between virtual desktops.

You can USE YOUR MOUSE in conjunction with ```$mod``` + ```RMB```! 

> NOTE: your mouse hover determines the *active window!*

<br>

**Keys to use with ```$mod```:**

<br>
<div align="center">
 <a href="">
    <img src="https://i3wm.org/docs/4.0/keyboard-layer1.png">
  </a>
</div>
<br>

**Keys to use with ```$mod + shift```:**

<br>
<div align="center">
 <a href="">
    <img src="https://i3wm.org/docs/4.0/keyboard-layer2.png">
  </a>
</div>
<br>

Start by launching Thunar with rofi: ```$mod + d``` + search ```thunar``` + press ```enter``` to launch.

Navigate to ```~/.config/i3/``` with thunar. Here you can replace ```config.txt``` with my provided [config.txt](https://github.com/TekkadanPlays/Getting-Started-with-eOS/blob/cd9552227b6f4c5f66b166faa395dabeb05afb11/config.txt) file.

If you prefer to configure i3 yourself, I recommend changing the default ```$mod``` key to ```alt```. This is far more comfortable for me.

- Search the ```config``` file for ```set $mod Mod4``` and replace ```Mod4``` with ```Mod1```

Whether you replaced or changed your own config file, press ```$mod + shift + r``` to hot reload the X environment. 

For me, this is ```alt + shift + r```.