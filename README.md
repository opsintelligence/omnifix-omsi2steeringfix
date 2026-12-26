# OMNIFIX

**OMSI 2 Steering & Utility Tool**

OMNIFIX is a Windows utility designed for OMSI 2. Its main purpose is to improve steering wheel handling, provide steering calibration and manage OMSI configuration files.

The application focuses on steering linearity, sensitivity, deadzones and input smoothing, with support for Logitech steering wheels and other compatible devices.

## Features

- OMSI 2 installation detection
- Support for Steam, non-Steam and portable installations
- Manual installation folder selection
- Configuration inspection
- Steering calibration
- Steering linearity adjustment
- Sensitivity adjustment
- Deadzone configuration
- Steering range configuration
- Input smoothing
- Custom steering response curves
- Live steering input visualization
- Wheel profiles
- Configuration backups and restoration
- Application logs

## Supported Hardware

Current target devices:

- Logitech G29
- Logitech G920
- Logitech G27
- Other compatible DirectInput steering wheels

Hardware compatibility may vary depending on the device and driver configuration.

## How It Works

OMNIFIX uses a DirectInput 8 proxy (`dinput8.dll`) to process steering input before it reaches OMSI 2.

The proxy applies the selected steering configuration while allowing other input functionality to pass through unchanged.

OMSI configuration files are backed up before modifications.

## Installation

1. Download the latest release.
2. Extract the application files.
3. Run `OMNIFIX.exe`.
4. Allow the application to detect your OMSI 2 installation or select its folder manually.
5. Connect your steering wheel.
6. Open Steering Fixer and configure your settings.
7. Apply the changes.

Close OMSI 2 before installing or updating the steering hook.

If OMSI is installed in a protected directory, administrator permissions may be required.

## Steering Settings

| Setting | Description |
|---|---|
| Deadzone | Defines the inactive area around the steering centre |
| Linearity | Adjusts the steering response curve |
| Sensitivity | Controls steering output gain |
| Steering Range | Configures the steering input range |
| Smoothing | Applies low-pass input filtering |
| Custom Curve | Allows manual steering response configuration |

## Compatibility

OMNIFIX is designed to work independently of Steam.

It identifies OMSI installations through their game files and configuration structure rather than Steam ownership or authentication.

Different OMSI installations may require additional compatibility testing.

## Backup and Restore

Before applying changes, OMNIFIX creates backups of relevant OMSI configuration files.

Users can restore the original steering hook and return to their previous configuration.

Always keep a backup of important configuration files.

## Development Status

OMNIFIX is currently under development. 

Features and compatibility are being tested. Not every hardware configuration or OMSI installation has been independently verified.

Feedback, bug reports and compatibility testing are welcome.

## Disclaimer

OMNIFIX is an independent community project and is not affiliated with or endorsed by the developers of OMSI 2 or Logitech.

OMSI 2 and all associated trademarks belong to their respective owners.

## License

See the LICENSE file for licensing information.
