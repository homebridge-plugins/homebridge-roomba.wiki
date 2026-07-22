## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Roomba` and install the `@homebridge-plugins/homebridge-roomba` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-roomba
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your iRobot account email and password (used to discover each robot's BLID and local password).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Roomba vacuums *should* be added to your Homebridge instance.
