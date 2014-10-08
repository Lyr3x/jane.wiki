#Autostart
Since jane is not yet a daemon [issue](https://github.com/Lyr3x/Jane/issues/3), we recommend using a cronjob.   

1. edit your crontab: `crontab -e`
2. add `@reboot nohup ruby /Users/[username]/Jane/jane.rb &` at the bottom
3. done
