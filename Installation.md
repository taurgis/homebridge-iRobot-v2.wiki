## 1. Install

### Homebridge UI & HOOBS

Go to the 'Plugins' page, search `homebridge-iRobot` and click 'Install'.

### Manually

This will only work if you use a platform that installs plugins globally.

```bash
sudo npm i homebridge-irobot-v2 -g
```

## 2. Configure

Suppose you use the Homebridge UI or HOOBS. In that case, after installing the plugin, a configuration screen will appear where you can enter your iRobot credentials for cloud devices and configure local devices.

If you are editing the configuration manually, see the [[Configuration]] page for JSON configuration templates and other optional settings.

## 3. Restart

And voila, your supported iRobot devices *should* be added to your Homebridge/HOOBS instance.