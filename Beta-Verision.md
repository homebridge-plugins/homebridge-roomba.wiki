If you're feeling brave, I also have a beta version, often with new features or code changes that needs testing. There are different methods of updating, based on the platform that you are running Homebridge on.

There is no need to uninstall your current version of the plugin for any of these platforms.

The current versions of the plugin are:

[![GitHub Workflow Status](https://img.shields.io/npm/v/@homebridge-plugins/homebridge-roomba2)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-roomba2?activeTab=versions) [![GitHub Workflow Status](https://img.shields.io/npm/v/@homebridge-plugins/homebridge-roomba2/beta)](https://www.npmjs.com/package/@homebridge-plugins/homebridge-roomba2?activeTab=versions)

### Homebridge (UI)

You can use the 'Install Previous Version' feature to install a beta version.

![Feature Icon](https://user-images.githubusercontent.com/43026681/109934132-11437580-7cc4-11eb-9e50-e504c8a754fc.png)

This icon can be used to select a version of the plugin to install. The latest beta version is usually at the top of the list.

### Homebridge (Docker)

If Homebridge is installed using Docker use the following commands.

To install the beta version:

```bash
docker exec <container-name> npm install @homebridge-plugins/homebridge-roomba2@beta
```

To revert back to the latest stable version:

```bash
docker exec <container-name> npm install @homebridge-plugins/homebridge-roomba2@latest
```

### Homebridge (CLI)

These commands will only work if you are using a platform which installs plugins globally.

To install the beta, run the following command in your Homebridge terminal. 

```bash
sudo npm install --unsafe-perm -g @homebridge-plugins/homebridge-roomba2@beta
```

To revert back to the stable version, run the following command in your Homebridge terminal.

```bash
sudo npm install --unsafe-perm -g @homebridge-plugins/homebridge-roomba2@latest
```

You will need to restart Homebridge each time you change the version of the plugin.

## Feedback
If you experience an issue with the beta package then do create an issue on GitHub and mention that you are using the beta 😄.

