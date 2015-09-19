#Autostart
1. get the value of PATH by running: `echo $PATH`
2. edit your crontab: `crontab -e`
3. add `PATH=[enter value from first command here]`
4. add `JANE_PATH=[path to your jane installation here]`
5. add `@reboot rake -f $JANE_PATH/Rakefile start` at the bottom
6. done
