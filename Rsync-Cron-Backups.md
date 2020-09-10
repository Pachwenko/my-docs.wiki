# Minecraft server backup examples with versioning

A few things first:
- It is not advisable to run cron jobs as root. Ensure all commands can be run by a non-root user.
- Cron has a limited PATH. Use full paths e.g. `/usr/bin/rsyc` not `rsync`
- When using any percent signs (`%`) cron will read the file incorrectly. All percent signs must be backslash escaped. e.g. `$(date "+\%A")`
- Don't use sudo when opening crontab `sudo crontab -e` and don't edit `/etc/crontab`. Instead become the user you want to run the cron as and do `crontab -e`
- Be careful using Rsync. Rsync will eat errors such as incorrect paths.
- Do research and ensure the commands can run outside of Cron. See https://serverfault.com/questions/449651/why-is-my-crontab-not-working-and-how-can-i-troubleshoot-it

Daily backups kept for 1 week (will make 7 folders, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday)

`36 01 * * * /usr/bin/rsync -aAX --delete /home/minecraft/minecraft/ /backups/d_$(date "+\%A") >> /var/log/backups.log 2>&1`


Weekly backups kept for 1 month

`48 02 * * 6 /usr/bin/rsync -aAX --delete /home/minecraft/minecraft/ /backups/weekly_$((($(date "+\%-d")-1)/7+1)) >> /var/log/backups.log 2>&1`


Monthly backups on 2nd day of the month at 1am. Kept for 1 year

`55 01 2 * * /usr/bin/rsync -aAX --delete /home/minecraft/minecraft/ /backups/monthly_$(date "+\%m") >> /var/log/backups.log 2>&1`





