⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Roomba",
   "email": "your-irobot-email",
   "password": "your-irobot-password",
   "platform": "Roomba"
}
```

- ⚠️ The `"platform": "Roomba"` line **must not** be changed
- Your iRobot account email and password are used to discover each robot's BLID and local password automatically - the plugin then talks to each Roomba directly over your local network. You can instead run `npx get-roomba-password` and enter the BLID and password per robot under `devices`. Newer j-series robots refuse to hand the password over - see [Common Errors](Common-Errors) for the cloud command that works instead.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `disableDiscovery` | `boolean` | - | Disable automatic discovery of Roomba devices. If you have multiple Roomba devices, you can disable discovery and manually configure each device. |
| `idleWatchInterval` | `number` | - | How often to poll Roomba's status when it is idle. Defaults to 15 minutes. |
| `externalAccessory` | `boolean` | - | Publish all Roomba devices as external accessories (independent HomeKit bridges) rather than part of the main Homebridge bridge. Can be overridden per device. |
| `debug` | `boolean` | - | Debug logging |
| `enableMatter` | `boolean` | - | Enable Homebridge Matter support when running on Homebridge v2 with Matter enabled. If Matter is unavailable or fails to initialize, the plugin automatically falls back to HAP (HomeKit Accessory Protocol). Defaults to enabled. |

## Device Settings

These sections are arrays: each entry is an object defining custom options for one device (or one group of settings). In the Homebridge UI these appear as their own sections in the plugin settings.

### devices (`devices`)

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `name` | `string` | - | Robot Vacuum Name |
| `model` | `string` | - | Robot Vacuum Model |
| `serialnum` | `string` | - | Robot Vacuum Serial Number |
| `blid` | `string` | - | Robot Vacuum BLID |
| `robotpwd` | `string` | - | Robot Vacuum Password |
| `ipaddress` | `string` | - | Robot Vacuum IP Address |
| `dockContactSensor` | `boolean` | `true` | Enable Dock Contact Sensor |
| `runningContactSensor` | `boolean` | - | Enable Running Contact Sensor |
| `binContactSensor` | `boolean` | - | Enable Bin Full Contact Sensor |
| `dockingContactSensor` | `boolean` | - | Returning Home Contact Sensor |
| `tankContactSensor` | `boolean` | - | Braava Water Tank Contact Sensor |
| `homeSwitch` | `boolean` | - | Home Switch |
| `cleanBehaviour` | `string` | `everywhere` | When Roomba is turned on |
| `mission` | `object` | - | Mission Info |
| `stopBehaviour` | `string` | `home` | When Roomba is turned off |
| `idleWatchInterval` | `number` | - | How often to poll Roomba's status when it is idle. Defaults to 15 minutes. |
| `externalAccessory` | `boolean` | - | Publish this Roomba as an external accessory (independent HomeKit bridge) rather than part of the main Homebridge bridge. Overrides the global setting for this device. |
