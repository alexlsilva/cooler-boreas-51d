## ADDED Requirements

### Requirement: Device discovery via USB HID
The system SHALL detect the Gamdias Boreas M2-51D cooler by scanning HID devices for vendor ID `0x1B80` and product IDs `0xB53A` or `0xB554` on interface 0.

#### Scenario: Cooler connected and detected
- **WHEN** the cooler is connected via USB and `/dev/hidraw*` device exists with VID `1B80` and PID `B53A`
- **THEN** the daemon opens the HID device and establishes communication

#### Scenario: Cooler not found
- **WHEN** no matching HID device is found
- **THEN** the daemon exits with an error message indicating the device was not found

### Requirement: Temperature sensor auto-detection
The system SHALL auto-detect CPU temperature by scanning `/sys/class/hwmon/` for sensor chips named `k10temp`, `coretemp`, `zenpower`, `cpu_thermal`, or `acpitz`, reading `temp1_input` (millidegrees Celsius).

#### Scenario: k10temp sensor available
- **WHEN** a hwmon chip named `k10temp` exists with `temp1_input`
- **THEN** the daemon reads temperature from that path

#### Scenario: Manual sensor path override
- **WHEN** `CpuTempPath` is specified in config.json
- **THEN** the daemon uses that path instead of auto-detection

### Requirement: Display temperature on 4-digit 7-segment display
The system SHALL send 64-byte HID output reports to display CPU temperature on the cooler's 4-digit display, using the protocol: header `0x3A 0xB5`, command `0x01`, 4 digit bytes (leftmost first, `0x20` for blank), decimal point flag, Celsius/Fahrenheit unit flag, CPU icon flag, and checksum.

#### Scenario: Display 45.7°C
- **WHEN** CPU temperature is 45.7°C
- **THEN** daemon sends packet with digits `0x20 0x20 0x45 0x07`, decimal=1, unit=Celsius, icon=CPU

#### Scenario: Display 100.0°C
- **WHEN** CPU temperature is 100.0°C
- **THEN** daemon sends packet with digits `0x01 0x00 0x00 0x00`, decimal=1, unit=Celsius, icon=CPU

#### Scenario: Temperature below 10.0°C
- **WHEN** CPU temperature is 5.0°C
- **THEN** daemon sends packet with digits `0x20 0x20 0x05 0x00`, decimal=1, unit=Celsius, icon=CPU

### Requirement: Initialization sequence
The system SHALL send an init packet (command `0x20`, all data bytes zero) once after connecting to the HID device, before any display packets.

#### Scenario: First connection
- **WHEN** daemon starts and opens the HID device
- **THEN** an init packet is sent before the first display update

### Requirement: Periodic display update
The system SHALL update the display at a configurable interval (default 500ms), reading the current temperature and sending a new display packet each cycle.

#### Scenario: Normal operation
- **WHEN** daemon is running with default config
- **THEN** display updates every 500ms with current CPU temperature

### Requirement: Non-root device access via udev rules
The system SHALL include udev rules granting mode `0666` to HID raw devices with `idVendor=="1b80"` and `idProduct=="b53a"` or `idProduct=="b554"`, allowing non-root access to `/dev/hidraw*`.

#### Scenario: Daemon runs without root
- **WHEN** udev rules are installed and daemon runs as a regular user
- **THEN** daemon can open `/dev/hidraw3` without sudo

### Requirement: Systemd service management
The system SHALL provide a systemd service that starts the daemon at boot (multi-user.target), restarts on failure with 5-second delay, and runs with the config at `/etc/boreas/config.json`.

#### Scenario: Boot startup
- **WHEN** system reaches multi-user.target
- **THEN** boreas service starts automatically

#### Scenario: Daemon crash recovery
- **WHEN** the boreas daemon process exits with non-zero status
- **THEN** systemd restarts the daemon after 5 seconds

### Requirement: Graceful shutdown
The system SHALL handle SIGINT and SIGTERM signals to cleanly close the HID device connection before exiting.

#### Scenario: SIGTERM received
- **WHEN** systemd stops the service (sends SIGTERM)
- **THEN** daemon closes HID device and exits cleanly

### Requirement: High temperature alert
The system SHALL send a desktop notification when CPU temperature exceeds 95.0°C.

#### Scenario: Overheating detected
- **WHEN** CPU temperature exceeds 95.0°C
- **THEN** a desktop notification is displayed warning of high temperature
