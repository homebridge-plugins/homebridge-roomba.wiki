Here are some of the common problems you may experience with the plugin and how to resolve them.

## Cannot Get the BLID or Password

The plugin talks to each Roomba directly and needs the robot's BLID and local password:

- Let the plugin discover them by entering your iRobot account email and password in the settings screen.
- If discovery does not work, run `npm run roomba:getpassword` and follow the prompts to read the BLID and password from the robot, then enter them per robot under `devices`.
- Getting the password requires holding the robot's `HOME` button until it plays a tone, at the moment the tool asks - timing matters.

## Roomba Not Found or Keeps Dropping

- The Roomba must be on the same network as Homebridge. Automatic discovery uses a local broadcast that does not cross subnets or VLANs.
- If your Roomba is on a different subnet, set its `ipaddress` under `devices` so the plugin connects directly instead of relying on discovery.
- Only one app can hold the Roomba's local connection at a time - if the official iRobot app is actively connected, the plugin may be unable to connect.

## Charging or Docked Status Looks Wrong

- The contact sensor reports "docked" from the robot's own status. After a configuration change, give it a poll cycle to settle (see `idleWatchInterval`).
- Restart Homebridge after any configuration change.

## Getting More Help

- Search the [existing issues](https://github.com/homebridge-plugins/homebridge-roomba/issues?q=is%3Aissue) - someone may have had the same problem.
- If not, please [open a support request](https://github.com/homebridge-plugins/homebridge-roomba/issues/new/choose) and include your Homebridge log (enable debug mode: Homebridge UI → Settings → Log Settings → debug level, then restart).
