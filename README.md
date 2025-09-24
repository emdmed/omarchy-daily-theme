# Theme Rotator

A bash script that automatically rotates Omarchy themes on a daily schedule using systemd timers.

## Features

- **Automatic Setup**: Installs systemd timer on first run
- **Daily Rotation**: Changes themes every day at 7:00 AM
- **Smart Cycling**: Rotates through all available themes alphabetically
- **Logging**: Maintains rotation logs for debugging
- **Zero Maintenance**: Set it once, runs automatically

## Prerequisites

- Linux system with systemd user services
- [Omarchy](https://github.com/omarchy/omarchy) desktop environment installed
- `omarchy-theme-set` command available in PATH
- Themes installed in `~/.config/omarchy/themes/`

## Installation

1. Download the script:
   ```bash
   curl -O https://raw.githubusercontent.com/username/repo/main/theme_rotator.sh
   chmod +x theme_rotator.sh
   ```

2. Run the script to install the timer:
   ```bash
   ./theme_rotator.sh
   ```

The script will automatically:
- Create systemd service and timer files
- Enable and start the timer
- Schedule daily theme rotation at 7:00 AM

## Usage

### Initial Setup
```bash
./theme_rotator.sh
```

### Manual Theme Rotation
```bash
./theme_rotator.sh --rotate
```

### Timer Management

Check timer status:
```bash
systemctl --user status theme-rotator.timer
```

View rotation logs:
```bash
journalctl --user -u theme-rotator.service
# or
tail -f ~/theme_rotation.log
```

Stop the timer:
```bash
systemctl --user stop theme-rotator.timer
```

Disable the timer permanently:
```bash
systemctl --user disable theme-rotator.timer
```

## How It Works

1. **Theme Discovery**: Scans `~/.config/omarchy/themes/` for available themes
2. **Current Detection**: Identifies the currently active theme via symlink
3. **Smart Rotation**: Cycles to the next theme alphabetically
4. **Theme Application**: Uses `omarchy-theme-set` to apply the new theme
5. **Logging**: Records all activities with timestamps

## Configuration

### File Locations
- **Themes Directory**: `~/.config/omarchy/themes/`
- **Current Theme Symlink**: `~/.config/omarchy/current/theme`
- **Log File**: `~/theme_rotation.log`
- **Systemd Files**: `~/.config/systemd/user/theme-rotator.*`

### Customizing Schedule

To change the rotation time, edit the timer file:
```bash
nano ~/.config/systemd/user/theme-rotator.timer
```

Modify the `OnCalendar` line:
```ini
OnCalendar=*-*-* 07:00:00  # Daily at 7:00 AM
OnCalendar=*-*-* 12:00:00  # Daily at noon
OnCalendar=Mon *-*-* 09:00:00  # Mondays at 9:00 AM
```

Then reload and restart:
```bash
systemctl --user daemon-reload
systemctl --user restart theme-rotator.timer
```

## Troubleshooting

### Theme Not Changing
- Verify themes exist: `ls ~/.config/omarchy/themes/`
- Check omarchy-theme-set: `which omarchy-theme-set`
- View logs: `journalctl --user -u theme-rotator.service`

### Timer Not Running
- Check timer status: `systemctl --user status theme-rotator.timer`
- Verify user services are enabled: `loginctl enable-linger $USER`
- Check system time: `timedatectl status`

### Permission Issues
- Ensure script is executable: `chmod +x theme_rotator.sh`
- Check file permissions in `~/.config/omarchy/`

### Log File Growing Large
Rotate logs manually:
```bash
mv ~/theme_rotation.log ~/theme_rotation.log.old
touch ~/theme_rotation.log
```

## Examples

### Successful Run Output
```
2025-09-24 07:00:01: Starting theme rotation...
2025-09-24 07:00:01: Current theme: dark-blue
2025-09-24 07:00:01: Found 5 themes: dark-blue light-green nord-theme solarized-dark tokyo-night
2025-09-24 07:00:01: Current theme index: 0
2025-09-24 07:00:01: Next theme index: 1
2025-09-24 07:00:01: Switching to theme: light-green
2025-09-24 07:00:02: Successfully applied theme: light-green
2025-09-24 07:00:02: Theme rotation completed successfully
```

## Uninstalling

To completely remove the theme rotator:

```bash
# Stop and disable timer
systemctl --user stop theme-rotator.timer
systemctl --user disable theme-rotator.timer

# Remove systemd files
rm ~/.config/systemd/user/theme-rotator.*

# Reload systemd
systemctl --user daemon-reload

# Optional: Remove log file
rm ~/theme_rotation.log
```

## Contributing

Feel free to submit issues and enhancement requests! Common improvements could include:

- GUI configuration interface
- Multiple rotation schedules
- Theme filtering/favorites
- Integration with other desktop environments

## License

This script is released under the MIT License. See LICENSE file for details.
