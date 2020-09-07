Auto start + stop minecraft server using systemd. Uses Screen to allow admin access

Copied from https://gist.github.com/justinjahn/4fe65b552b0622662420928cc8ffc7c0

```
[Unit]
Description=Minecraft Server
After=network.target

[Service]
WorkingDirectory=/home/minecraft/minecraft
KillMode=none

User=minecraft
Group=minecraft

Restart=always

ExecStart=/usr/bin/screen -DmS mc-server /usr/bin/bash /home/minecraft/minecraft/start.sh

ExecStop=/usr/bin/screen -p 0 -S mc-server -X eval 'stuff "say SERVER SHUTTING DOWN IN 15 SECONDS..."\015'
ExecStop=/bin/sleep 5
ExecStop=/usr/bin/screen -p 0 -S mc-server -X eval 'stuff "say SERVER SHUTTING DOWN IN 10 SECONDS..."\015'
ExecStop=/bin/sleep 5
ExecStop=/usr/bin/screen -p 0 -S mc-server -X eval 'stuff "say SERVER SHUTTING DOWN IN 5 SECONDS..."\015'
ExecStop=/bin/sleep 5
ExecStop=/usr/bin/screen -p 0 -S mc-server -X eval 'stuff "save-all"\015'
ExecStop=/usr/bin/screen -p 0 -S mc-server -X eval 'stuff "stop"\015'

[Install]
WantedBy=multi-user.target
```

Access admin with `screen -R mc-server`