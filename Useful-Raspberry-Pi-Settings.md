# Raspberry Pi Settings

### Terminal Shortcut 
This is useful for debugging, as we need to have gui running and pygame normally hides everything.

from [here](https://katescomputingcapers.wordpress.com/2012/11/06/keyboard-shortcuts-on-the-raspberry-pi/) Edit the file (on raspbian jessie) `leafpad ~/.config/openbox/lxde-pi-rc.xml `.

```
<keybind key="F4">
    <action name="Execute">
        <execute>lxterminal</execute>
    </action>
</keybind>
``` 