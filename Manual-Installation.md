# Installation and Configuration

This page guides you through installing, configuring, and running the RustBerry-PoE-Monitor.

## Installation

There are two primary ways to install the monitor: the easy installation script (recommended) or manually.

### Recommended: Easy Installation Script

This script automates the process of downloading the correct binary, placing it in `/usr/local/bin`, enabling the I2C interface, and setting up a systemd service to run the monitor automatically on boot.

Run the following command as a user with `sudo` privileges:

```bash
curl -sSL https://rustberry.jackra1n.com/install | sudo bash
```

The script will:

1.  Detect your Raspberry Pi's architecture (aarch64 or armv7l).
2.  Download the latest pre-compiled binary for your architecture from GitHub Releases.
3.  Place the binary in `/usr/local/bin/rustberry-poe-monitor` and make it executable.
4.  Attempt to enable the I2C interface using `raspi-config nonint`. **A reboot is often required** for this change to fully take effect.
5.  Create a systemd service file (`/etc/systemd/system/rustberry-poe-monitor.service`).
6.  Configure the service to run as the user who invoked the installation script (using `sudo`). This ensures the monitor can find the user-specific configuration file.
7.  Enable and start the systemd service.

After running the script, it's recommended to **reboot your Raspberry Pi**.

### Manual Installation

If you prefer to install manually or need more control:

1.  **Download Binary:** Go to the [Releases Page](https://github.com/jackra1n/RustBerry-PoE-Monitor/releases) and download the pre-compiled binary matching your Raspberry Pi's architecture (`aarch64` or `armv7l`).
2.  **Place Binary:** Move the downloaded binary to a location in your system's PATH, for example `/usr/local/bin`:
    ```bash
    # Example assuming downloaded file is rustberry-poe-monitor-aarch64
    sudo mv rustberry-poe-monitor-aarch64 /usr/local/bin/rustberry-poe-monitor
    sudo chmod +x /usr/local/bin/rustberry-poe-monitor
    ```
3.  **Enable I2C:** Ensure the I2C interface is enabled on your Raspberry Pi. You can usually do this via `sudo raspi-config` -> Interface Options -> I2C -> Enable. **A reboot is required** after enabling I2C.
4.  **Grant Permissions:** The user who will run the monitor needs permission to access the I2C device. Add the user to the `i2c` group (replace `<your_username>` with the actual username):
    ```bash
    sudo usermod -aG i2c <your_username>
    ```
    The user will need to **log out and log back in** (or reboot) for the group change to take effect.
5.  **(Optional) Setup Systemd Service:** To run the monitor automatically on boot, create a systemd service file:
    ```bash
    sudo nano /etc/systemd/system/rustberry-poe-monitor.service
    ```
    Paste the following content, **replacing `<your_username>`** with the user the service should run as (the same user added to the `i2c` group):
    ```ini
    [Unit]
    Description=RustBerry PoE Monitor
    After=network.target

    [Service]
    # Ensure this user exists and is in the 'i2c' group
    User=<your_username>
    ExecStart=/usr/local/bin/rustberry-poe-monitor
    Restart=always
    RestartSec=30

    [Install]
    WantedBy=multi-user.target
    ```
    Save the file (Ctrl+O, Enter, Ctrl+X in nano). Then enable and start the service:
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable rustberry-poe-monitor.service
    sudo systemctl start rustberry-poe-monitor.service
    ```

## Configuration

Configuration is now handled exclusively via a TOML file located at:

```
$HOME/.config/rustberry-poe-monitor/config.toml
```

(Where `$HOME` is the home directory of the user running the application - typically `/home/pi` or the user specified in the systemd service file).

**Important:** If this file or the `.config/rustberry-poe-monitor` directory does not exist when the application starts, it will be **automatically created** with default settings. You can then edit this file to customize behavior.

**Note on Defaults:** The default configuration values are generally very sensible and provide a good starting point. You may not need to change them unless you have specific requirements.


**Available Options:**

*   **`[display]`**
    *   `brightness` (Default: `2`): Sets the OLED brightness level (0 = dimmest, 4 = brightest).
        *   *Recommendation:* Level `2` is quite bright and likely sufficient for most environments. For maximum OLED lifespan and burn-in prevention, consider using level `0` (dimmest) or enabling `screen_timeout` (default).
    *   `screen_timeout` (Default: `300`): Time in seconds before the screen dims to the lowest brightness (set to 0 to disable timeout). Used for OLED burn-in prevention.
    *   `enable_periodic_off` (Default: `false`): Set to `true` to enable a cycle where the display turns completely off and then back on periodically. Helps prevent burn-in.
    *   `periodic_on_duration` (Default: `10`): If periodic off is enabled, duration (seconds) the display stays ON during the cycle.
    *   `periodic_off_duration` (Default: `20`): If periodic off is enabled, duration (seconds) the display stays OFF during the cycle.
    *   `refresh_interval_ms` (Default: `1000`): How often (in milliseconds) the display and system stats are updated. Lower values are faster but use more CPU.
*   **`[fan]`**
    *   `temp_on` (Default: `60.0`): CPU temperature (Celsius) at which the fan turns on.
    *   `temp_off` (Default: `50.0`): CPU temperature (Celsius) at which the fan turns off.

**Example `config.toml`:**

```toml
# RustBerry-PoE-Monitor Configuration

[display]
# Brightness level: 0 (dimmest) to 4 (brightest)
# Default: 2
brightness = 2

# Screen timeout settings (in seconds)
# Time before screen dims to the lowest brightness (set to 0 to disable timeout).
# Default: 300
screen_timeout = 300

# Periodic Display Off Feature
# Default: false
enable_periodic_off = false
# Duration (in seconds) the display stays ON before turning OFF periodically.
# Default: 10
periodic_on_duration = 10
# Duration (in seconds) the display stays OFF periodically.
# Default: 20
periodic_off_duration = 20

# Refresh interval for the display update loop (in milliseconds).
# Lower values update faster but use slightly more CPU.
# Default: 1000 (1 second)
refresh_interval_ms = 1000

[fan]
# Temperature thresholds for fan control (Celsius)
# Default: 60.0
temp_on = 60.0   # Temperature at which the fan turns on
# Default: 50.0
temp_off = 50.0  # Temperature at which the fan turns off
```

## Running

### As a Service (Recommended)

If you used the installation script or manually created the systemd service, the monitor should already be running in the background. You can manage it using standard `systemctl` commands:

*   Check status: `sudo systemctl status rustberry-poe-monitor.service`
*   Stop: `sudo systemctl stop rustberry-poe-monitor.service`
*   Start: `sudo systemctl start rustberry-poe-monitor.service`
*   Restart: `sudo systemctl restart rustberry-poe-monitor.service`
*   View logs: `journalctl -u rustberry-poe-monitor.service -f`

### Manually

You can also run the binary directly from your terminal, typically for testing or debugging purposes:

```bash
/usr/local/bin/rustberry-poe-monitor
```

When run manually, it will look for the configuration file in the *current user's* home directory (`$HOME/.config/rustberry-poe-monitor/config.toml`). Press `Ctrl+C` to stop it.

---
