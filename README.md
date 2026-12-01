# Dream Displays – Extended Height

An extended height modification of [Dream Displays](https://github.com/arnodoelinger/dreamdisplays) for **Minecraft 26.3 (Fabric)**.

This fork modifies Dream Displays to support display coordinates beyond the original vertical coordinate storage limitation.

## What's Changed?

### Extended Vertical Coordinate Support

The original implementation packed display coordinates into a single `Long`, allocating only 12 bits to the Y coordinate. This restricted the signed Y coordinate range to -2048 through 2047.

This fork changes the storage implementation to store each coordinate independently using integer database columns.

Changes include:

- Separate X, Y and Z storage for both display corners.
- Updated display saving and loading logic.
- Extended vertical coordinate validation in the creation command.
- Support for a configured Y-coordinate range of -30000 to 30000.

## Compatibility

| Component | Version |
|---|---|
| Minecraft | 26.3 |
| Mod Loader | Fabric |
| Java | Java 25 |
| Base Mod | Dream Displays 1.10.11 |

## Building

Clone the repository:

```bash
git clone https://github.com/kloudmaster9/dreamdisplays-extended-height.git
cd dreamdisplays-extended-height
```

Build the Fabric project:

```bash
./gradlew --no-configuration-cache :platform:client:fabric:build
```

On Windows, use:

```powershell
.\gradlew.bat --no-configuration-cache :platform:client:fabric:build
```

The resulting JAR can be found in:

```text
build/libs/
```

Project Status

The extended height functionality has been tested and is working as expected. While no major issues have been encountered so far, unexpected bugs or compatibility issues may still arise. Further fixes and improvements may be made as issues are reported.

## Credits

This project is based on [Dream Displays](https://github.com/arnodoelinger/dreamdisplays), originally developed by its respective contributors.

All original credits, licensing terms and attributions remain applicable. Please refer to the original project and the included licence.

## Maintainer

**kloudmaster9**

Modified for extended vertical coordinate support and Minecraft 26.3 compatibility.
