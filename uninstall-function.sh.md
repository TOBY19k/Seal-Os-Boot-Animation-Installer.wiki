## Function in [uninstall-function.sh](https://github.com/TOBY19k/Seal-Os-Boot-Animation-Installer/blob/main/META-INF/addons/uninstall-function.sh)
### run_uninstall_script
This function is made to extract and run uninstall-script located at META-INF/com/google/android/uninstall-script.
#### WARNING!
Make sure to use the `end` Dynamic Installer function at the end of uninstall-script other wise the normal install script will run after it.
#### Examples
META-INF/com/google/android/uninstall-script
```
#!/sbin/sh
#Your uninstall script here
end "-- Done Uninstalling --"
```
META-INF/com/google/android/updater-script
```
#Add this after the #Your script starts here: comment
if [[ $(basename "${installzip,,}") == uninstall.zip ]]; then
   run_uninstall_script
fi
#Your install script here
```