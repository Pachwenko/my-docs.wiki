# Minecraft server backup examples (crontab)

Daily backups kept for 1 week (will make 7 folders, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday)

`36 01 * * * rsync -aAX --delete /home/pachwenko/minecraft/ /backups/daily_$(date +%A) >> /var/log/backups.log`


Weekly backups kept for 1 month

`48 02 * * 6 rsync -aAX --delete /home/pachwenko/minecraft/ /backups/weekly_$((($(date +%-d)-1)/7+1)) >> /var/log/backups.log`


Monthly backups on 2nd day of the month at 1am. Kept for 1 year

`55 01 2 * * rsync -aAX --delete /home/pachwenko/minecraft/ /backups/monthly_$(date +%m) >> /var/log/backups.log`





