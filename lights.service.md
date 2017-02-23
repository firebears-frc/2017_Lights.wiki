```
[Unit]
Description=Lights animation
After=fcserver.service

[Service]
Type=simple
Restart=always
RestartSec=1
ExecStart=/home/pi/2016_Lights/service/lights/run

[Install]
WantedBy=multi-user.target
```