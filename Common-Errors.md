Here are some of the common problems you may experience with the plugin and how to resolve them.

## Cannot Get the BLID or Password

The plugin talks to each Roomba directly and needs the robot's BLID and local password:

- Let the plugin discover them by entering your iRobot account email and password in the settings screen.
- If discovery does not work, run `npx get-roomba-password` and follow the prompts to read the BLID and password from the robot, then enter them per robot under `devices`.
- Getting the password requires holding the robot's `HOME` button until it plays a tone, at the moment the tool asks - timing matters.

### Newer j-series robots will not give up the password

Recent j-series firmware (for example a j9+ on `ruby+24.29.6`) no longer hands
out the local password. The robot answers the request with its name, BLID and
firmware, but reports `pw: 0` and the tool ends with "Error getting password".
No amount of button-holding changes this - the robot simply does not support it
any more.

Ask your iRobot account for the password instead:

```bash
npx get-roomba-password-cloud "<your iRobot email>" "<your iRobot password>"
```

That prints the BLID and password for every robot on the account. Two notes:

- It is the same `dorita980` library the plugin already uses, run on your own
  machine. Your credentials go to iRobot and nowhere else, and once you have the
  password you never need to run it again.
- Outside the US, set your country first, for example
  `IROBOT_COUNTRY_CODE=GB npx get-roomba-password-cloud ...`

> [!NOTE]
> `npm run roomba:getpassword` appears in older documentation. That only works
> from a manual checkout of the plugin's source - a Homebridge UI install has no
> package scripts to run. `npx get-roomba-password` works for both.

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
