## Raspberry Pi setup

* Image your SD chip with the latest version of Raspbian Jesse.

* Resize your chip using `sudo raspi-config` . You can also change the boot options so Jessie doesn't start up in the windowing environment.
```
sudo raspi-config
sudo apt-get update
sudo apt-get upgrade
sudo rpi-update
sudo apt-get install git emacs cmake ant cheese
```

* Loading the Fadecandy server:
```
wget https://github.com/scanlime/fadecandy/archive/package-02.tar.gz
tar -xf package-02.tar.gz
sudo mv fadecandy-package-02 /etc/
sudo chown -R root:root /etc/fadecandy-package-02
```

Add a fadecandy config file at [`/home/pi/fcserver.config`](fcserver.config) whose contents will depend on your lighting setup.
Add a systemd unit file at [`/lib/systemd/system/fcserver.service`](fcserver.service)
Set up auto-run using systemctl: 

```
sudo chown root:root /lib/systemd/system/fcserver.service
sudo chmod 644 /lib/systemd/system/fcserver.service
sudo systemctl daemon-reload
sudo systemctl enable fcserver.service
```

Note that the fadecandy server will be running on port 7890. 

* Set up our lights application:

```
cd
git clone https://github.com/firebears-frc/2017_Lights.git
cd 2017_Lights
ant install
```

Set up a systemd unit file at: [`/lib/systemd/system/lights.service`](lights.service)
Reload and enable, as above.
