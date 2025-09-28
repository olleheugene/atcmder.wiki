# Pre-defined Command List Feature:
- Each list can contain up to 10 commands, and you can create up to 10 groups.
![](https://github.com/olleheugene/atcmder/blob/main/wiki/atcmder_groups.png)
- Supports adding commands directly in the ATCMDer input window, which are automatically saved.
- Supports editing command lists by modifying a YAML file using a text editor.
![](https://github.com/olleheugene/atcmder/blob/main/wiki/atcmder_groupeditor.png)
- You can also load a command list YAML file and map each command to a button for easy execution.(Menu > Commands > Load command list) 
![](https://github.com/olleheugene/atcmder/blob/main/wiki/atcmder_group_number.png)

# YAML structure
```
- index: 0
  checked: false
  title:
    text: 'help'
    disabled: false
  time: 5.0
  hexmode: false
```
- index: Determines the order of the command in the list.
- checked: Indicates whether the command is active/enabled.
- text: Serial command or display text. If disabled is true, this text will be used as the title.
- time: Time to wait after sending the command (in seconds).
- hexmode: true, the command will be sent as HEX code.

