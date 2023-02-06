## Here we will explain how to use the ba function in [bootanimation-function.sh](https://github.com/TOBY19k/Seal-Os-Boot-Animation-Installer/blob/main/META-INF/addons/bootanimation-function.sh)
### ba <-b|-backup/-f|-find/-r|-restore> <-b|-backup/-r|-restore>
This function is made to find, backup, and restore boot animations. **Note** that the backup and restore options will not work if  the native_anim variable is not defined.
* -b or -backup
  * Back up boot animation

  Here's a example`ba -b`
* -f or -find
  * Find bootanimation.zip any where in /system and /oem if nothing is found in /system then make the native_anim variable 

  Here's a example`ba -f`. If -f is the 
  first option then you can add -r or -b as 
  a second opinion for example `ba -f -b` 
* -r or -restore 
  * Restore boot animation 
 
  Here's a example`ba -r`

