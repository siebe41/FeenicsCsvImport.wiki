# Feenics CSV Import — Wiki

Welcome to the Feenics CSV Import wiki. This tool bulk-imports people from CSV files into the Feenics (Acre Security) cloud access control platform and assigns scheduled access levels based on age.

## Pages

- [User Guide](https://github.com/siebe41/FeenicsCsvImport/wiki/User-Guide) — step-by-step instructions for using the application
- [CSV Specification](https://github.com/siebe41/FeenicsCsvImport/wiki/CSV-Specification) — detailed format requirements for the import file
- [Access Level Rules](https://github.com/siebe41/FeenicsCsvImport/wiki/Access-Level-Rules) — how age-based scheduling works
- [Badge Listener](https://github.com/siebe41/FeenicsCsvImport/wiki/Badge-Listener) — system-tray badge scanner for desk login check-ins
- [Troubleshooting](Troubleshooting.md) — common errors and how to resolve them

## Quick Start

1. Launch `FeenicsCsvImport.Gui.exe`
2. Enter your Feenics API credentials (API URL, Instance, Username, Password)
3. Configure access level rules or use the defaults
4. Click **Export Template** to get a blank CSV, fill it in with your member data
5. Click **Browse** to select the CSV file
6. Click **Preview** to review calculated dates
7. Click **Start Import**

## Quick Start — Badge Listener

1. Launch `FeenicsCardSwipeMonitor.exe`
2. Right-click the Shield icon in the system tray → **Settings**
3. Enter your Feenics Instance, Username, Password, and COM port
4. Click **Test Connection** to verify
5. Click **Save & Encrypt**
6. Scan a badge — a DESK LOGIN note is posted to the cardholder's profile


## Project Links

- [GitHub Repository](https://github.com/siebe41/FeenicsCsvImport)
- [Feenics / Acre Security](https://www.acresecurity.com/)
