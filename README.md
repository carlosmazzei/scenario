# Scenario Automation Integration

[![GitHub Release][releases-shield]][releases]
[![License][license-shield]](LICENSE)
![Project Maintenance][maintenance-shield]
[![Community Forum][forum-shield]][forum]
![Codecov][coverage-shield]


A Home Assistant custom integration to monitor and control devices connected using Scenario Automation IFSEI Classic.

**This integration will set up the following platforms:**

| Platform | Description                      |
| -------- | -------------------------------- |
| `light`  | Common, dimmable, and RGB lights |
| `cover`  | Covers connected through scenes  |

## Installation

You can install this component in two ways: via [HACS](https://github.com/hacs/integration) or manually.

### Prerequisites

- Home Assistant 2024.6.0 or newer.
- A Scenario Automation IFSEI Classic reachable over the network.

You must have a YAML configuration file to set up the devices. The default path and filename for this file is `<ha_configuration_path>/scenario_device_config.yaml`. You can find an example in [`config/scenario_device_config.yaml`](config/scenario_device_config.yaml).

This file has three sections:

| Section  | Description                                                |
| -------- | ---------------------------------------------------------- |
| `zones`  | Rooms, referenced by id and used as the suggested area     |
| `lights` | Light devices                                              |
| `shades` | Covers (curtains, blinds)                                  |

All three sections are optional, but every `zone` referenced by a light or shade must be defined in `zones`.

**Each section has its own requirements. Please refer to [pyscenario](https://github.com/carlosmazzei/pyscenario) for more information about each.**

### Option A: Installing via HACS

If you have HACS installed, follow these steps:

1. Go to the HACS menu.
2. Select the three dots and choose "Custom Repositories".
3. Copy and paste the URL: `https://github.com/carlosmazzei/scenario`.
4. Select "Integration" in the Category dropdown and add the repository.
5. Open "Scenario Automation Integration" in HACS and download it.
6. Reboot Home Assistant.

To upgrade, download the new version in HACS and reboot Home Assistant. See the [changelog](CHANGELOG.md) for what changed in each version.

### Option B: Manual Installation (custom_component)

Prerequisite: SSH into your server. [Home Assistant Add-on: SSH server](https://github.com/home-assistant/hassio-addons/tree/master/ssh)

1. Clone the repository: `git clone https://github.com/carlosmazzei/scenario`.
2. If it doesn't exist, create a `custom_components` directory where your `configuration.yaml` file resides. This is usually in the config directory of Home Assistant: `mkdir ~/.homeassistant/custom_components`.
3. Copy the `scenario` directory within the `custom_components` directory of your Home Assistant installation: `cp -R scenario/custom_components/scenario/ ~/.homeassistant/custom_components`.
4. (Optional) Delete the git repository: `rm -Rf scenario/`.

    After a correct installation, your configuration directory should look like the following:

    ```shell
    └── ...
    └── configuration.yaml
    └── secrets.yaml
    └── custom_components
        └── scenario
            └── __init__.py
            └── config_flow.py
            └── const.py
            └── ...
    ```

5. Reboot Home Assistant.

## Component Configuration

Once the component has been installed, you need to configure it using the web interface:

1. Go to "Settings -> Devices & Services".
2. Perform a hard refresh in your browser (Shift + Reload).
3. Click "+ Add Integration".
4. Search for "Scenario Automation (IFSEI Classic)".
5. Select the integration and follow the setup workflow.

The setup form asks for:

| Field    | Description                                |
| -------- | ------------------------------------------ |
| Host     | IPv4 address of the IFSEI (hostnames are not accepted) |
| Port     | Command port of the IFSEI                  |
| Protocol | `TCP` (the only supported protocol)        |

**Important**: This integration uses [pyscenario](https://github.com/carlosmazzei/pyscenario) to connect to the IFSEI device, and currently only the TCP protocol is implemented.

### Options Flow

This component implements an options flow with three parameters that can be configured:

| Parameter       | Description                                                             | Default Value |
| --------------- | ----------------------------------------------------------------------- | ------------- |
| Send delay      | Delay between messages, in seconds (0.1 to 0.5). IFSEI usually needs at least 0.2 | 0.2 s |
| Reconnect       | Reconnect after a failed first connection or a lost connection          | True          |
| Reconnect Delay | Delay between retries, in seconds (5 to 60)                             | 30 s          |

**Important**:

- If the first connection fails and Reconnect is True, the integration loads with its devices unavailable and keeps retrying. If Reconnect is False, Home Assistant retries the whole setup later.
- If an established connection drops and Reconnect is False, the devices stay unavailable until you reload the integration or restart Home Assistant.
- Commands sent while the connection is down are discarded, so nothing changes unexpectedly after reconnecting.

## Usage

After installation and configuration, you can start using the integration to control and monitor your connected devices. You will be able to manage lights and covers directly from the Home Assistant interface. Use the automation capabilities of Home Assistant to create complex scenarios and routines involving your devices.

## Covers

Each shade needs three addresses: `address1` (up), `address2` (stop) and `address3` (down).

### Position tracking

Position tracking needs physical relay feedback. Add the relay module and channels to the shade:

```yaml
shades:
  - id: 2
    name: Persiana LD
    zone: 10
    address1: "0005"
    address2: "0006"
    address3: "0007"
    module: 0
    open_channel: 3
    close_channel: 4
```

With all of `module`, `open_channel` and `close_channel` set, the cover:

- reports `opening` and `closing` while the relay is energised;
- estimates its position from how long the relay stays energised;
- supports setting a target position.

Keep these limitations in mind:

- The position is an estimate based on a fixed full travel time of 30 seconds, which is not configurable yet.
- The position starts at 50% after Home Assistant restarts. Fully open or close the cover (for at least the full travel time) to resynchronise it.

Shades without relay configuration only support open, close and stop, and Home Assistant treats their state as assumed.

## Troubleshooting

If you encounter any issues, ensure that:

1. Your YAML configuration file is correctly formatted and located in the specified path.
2. Your Home Assistant instance is up to date.
3. The devices are properly connected and reachable over the network.

To collect debug logs, add the following to `configuration.yaml` and restart:

```yaml
logger:
  logs:
    custom_components.scenario: debug
```

The `pyscenario` library follows the log level of the integration.

Refer to the [pyscenario documentation](https://github.com/carlosmazzei/pyscenario) for detailed information on device requirements and configurations.

## Contributions Are Welcome

If you want to contribute to this project, please read the [Contribution Guidelines](CONTRIBUTING.md).

***

[forum-shield]: https://img.shields.io/badge/community-forum-brightgreen.svg?style=for-the-badge
[forum]: https://community.home-assistant.io/
[license-shield]: https://img.shields.io/github/license/carlosmazzei/scenario.svg?style=for-the-badge
[maintenance-shield]: https://img.shields.io/badge/maintainer-Carlos%20Mazzei-blue.svg?style=for-the-badge
[releases-shield]: https://img.shields.io/github/release/carlosmazzei/scenario.svg?style=for-the-badge
[releases]: https://github.com/carlosmazzei/scenario/releases
[coverage-shield]: https://img.shields.io/codecov/c/github/carlosmazzei/scenario?style=for-the-badge
