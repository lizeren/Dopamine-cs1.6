# Dopamine - Counter-Strike 1.6 Multihack

This repository is a fork of [Dopamine](https://github.com/KleskBY/Dopamine), a Counter-Strike 1.6 multihack with various features including aimbot, ESP, and other enhancements.

## Features

- **Ragebot** - Advanced aimbot with multiple targeting options
- **Legitbot** - Weapon-specific aimbot configurations
- **ESP** - Visual enhancements including player boxes, names, and more
- **Removals** - No recoil, no spread, no flash
- **Misc** - Various utility features

## Configuration

The hack uses a configuration file located at:
```
%AppData%\Roaming\settings.ini
```

An example configuration file (`settings.ini`) is included in the repository.

## Building

1. Open `Dopamine.sln` in Visual Studio
2. Build the solution (Debug or Release configuration)
3. The compiled DLL will be in the `Debug` or `Release` folder

## Usage

1. Inject the compiled DLL into Counter-Strike 1.6 using your preferred injector [(Extreme Injector v3)](https://github.com/master131/ExtremeInjector)
2. Press `Insert` (or configured menu key) to open the menu
3. Configure your settings and save them using the "Save" button

## Changelog

### Recent Improvements

- **Fixed configuration save/load system** - Configurations now properly save to and load from `settings.ini`
- **Fixed crash on injection during gameplay** - Added timeouts and safety checks to prevent infinite loops
- **Fixed menu initialization** - Added proper null pointer checks and exception handling
- **Fixed Legitbot weapon selection** - Weapon-specific aimbot options now display correctly
- **Improved cleanup** - Proper hook cleanup on DLL unload to prevent crashes

### Known Issues

- Legitbot may have issues when loading from existing `.ini` files with invalid weapon selection values
- Some menu options may need manual adjustment after loading old configuration files

## Disclaimer

This software is for educational and security research purposes only. Use at your own risk.

## License

See LICENSE file for details.
