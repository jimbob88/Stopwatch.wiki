# General GUI Usage

![Figure 1.1](https://user-images.githubusercontent.com/9913366/52903511-55b36400-3216-11e9-9187-c4de21c6b106.png)

Above is the default GUI on Ubuntu 18.04 Bionic. The default title is _Simple Stopwatch_, this can be changed from the file menu: `File -> Change Title`

To start counting press the `Start` button, which should change to `Pause`, which when selected should change to `Unpause` etc. 

# Understanding the History File

The history file - found in either `C:\Users\[Your Name]\Stopwatch` or `~/.stopwatch` - is a text file with a record of all processes completed within the stopwatch. Changing the name of your stopwatch from the default (`Simple Stopwatch`) writes to the text file your current title.

It records data in the following format:
```
    Window Title
YYYY:MM:DD HH:MM:SS Action
    STOPPED
```
Actions are in the following formats:
```
Started
Paused at: HH:MM:SS
Unpaused at: HH:MM:SS
```
The aforementioned  format `HH:MM:SS` dictates the amount of time that has passed overall.