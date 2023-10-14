This section will give a short overview of the web editor provided by the plugin.

## Web Editor Command
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm editor <target>`  
__Permission__: `pdm.web.editor`  
The command provides a link to a website, e.g. http://\<IP\>:\<port\>/editor?id=\<random uuid\>.  
The UUID in the link is random and not connected to the player!

## Apply Command
__Usability__: ![](https://badgen.net/badge/Usable/All/green)  
__Full command__: `/pdm apply <cmdCode>`  
__Permission__: `pdm.web.apply`  
This command applies the changes made in the web editor too the server.

## Web Editor
After using the [`editor`](#Web-Editor-Command) command to gain access to an editor you will be greeted with something, which should roughly look like this:  
![](https://github.com/Conorsmine/PlayerDataManipulator/blob/master/Images/editor_example.png)  
After going through the editor and making the changes needed, press the green "⎙ Save" button.  
Once you click on the button, a popup will appear:  
![](https://github.com/Conorsmine/PlayerDataManipulator/blob/master/Images/editor_apply_changes.png)  
Execute the provided command on your server. After which the changes you made should be applied to the player.  
If any issue should have occurred, use the [`errorReport`](https://github.com/Conorsmine/PlayerDataManipulator/blob/master/Images/editor_apply_changes.png) command to create an error log and submit an [Issue](https://github.com/Conorsmine/PlayerDataManipulator/issues) or contact me directly.

*__Note__: This is the first time I've created such a website or the code affiliated with it;*  
*Any tips and suggestions would be greatly appreciated.*  
*Furthermore, the editor does not support "hot reloading"; It will not update to the current state of the player upon reloading.*