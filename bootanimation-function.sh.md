## Function in [bootanimation-function.sh](https://github.com/TOBY19k/Seal-Os-Boot-Animation-Installer/blob/main/META-INF/addons/bootanimation-function.sh)
### ba <-b|-backup/-f|-find/-r|-restore> [optional: <-b|-backup/-r|-restore>]
This function is made to find, backup, and restore boot animations. 
#### WARNING!
*The backup and restore options will not work if  the native_anim variable is not defined.*
* -b or -backup
  * Back up boot animation to the users selection (options are /sdcard, /external_sd, and /usb-otg)
* -f or -find
  * Find bootanimation.zip any where in /system and /oem if nothing is found in /system then make the native_anim variable  
* -r or -restore 
  * Restore boot animation from the users selection (options are /sdcard, /external_sd, and /usb-otg) then deletes the backup folder
#### Examples
```bash
#backup boot animation
ba -b #or ba -backup 
#find boot animation
ba -f #or ba -find 
#if you have find as the first option then,
#you can add the restore or backup option after it
ba -find -restore 
ba -find -backup
#restore boot animation
ba -r #or ba -restore 
```

