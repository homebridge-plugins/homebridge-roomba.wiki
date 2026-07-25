## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Roomba` and install the `@homebridge-plugins/homebridge-roomba` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-roomba
```

> [!IMPORTANT]
> **Upgrading from version 1.x?** This is a breaking change. Version 1.x was an *accessory* plugin (an `"accessory": "Roomba2"` entry in the `accessories` section of your `config.json`); version 2.0.0 and later is a *platform* plugin instead. After upgrading you must:
>
> 1. Fully uninstall the old 1.x plugin first, so its settings screen cannot re-save the old entry.
> 2. Delete any `"accessory": "Roomba2"` object from the `accessories` array of your `config.json` — if it is left behind, Homebridge logs `No plugin was found for the accessory "Roomba2"`.
> 3. Configure the plugin under `platforms` instead, as described below. You can reuse the `blid`, `robotpwd` and `ipaddress` values from your old accessory entry in a `devices` entry.
> 4. If you used a child bridge, set that up again on the new platform block.

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin where you can enter your iRobot account email and password (used to discover each robot's BLID and local password).

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your Roomba vacuums *should* be added to your Homebridge instance.
