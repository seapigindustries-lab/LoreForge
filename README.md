# LoreForge
A structured template filler and compilation engine for multi-page printable character sheets and personal dossiers

<div align="center">
  <img src="assets/logo/logo.svg" alt="LoreForge Logo" width="128"/>
</div>

## Description
LoreForge is a native Windows 11 desktop application that enables users to create, manage, and compile structured character sheets and personal dossiers using customizable templates. It functions as both a template filler and compilation engine, producing multi-page printable documents in 8.5" x 11" Letter format.

The application is designed for role-players, storytellers, and character developers who need a flexible system for creating detailed character profiles that can be easily compiled into printable documents.

## Installation
1. Clone this repository: `git clone https://github.com/username/loreforge.git`
2. Open the solution file in Visual Studio 2022 or later
3. Build the solution (requires .NET 9 SDK)
4. Run `dotnet run --project LoreForge` from the project root

## Usage
```bash
# Start LoreForge
dotnet run --project LoreForge

# Import template
LoreForge import my-template.json

# Create new character
dotnet run --project LoreForge -- create-character "CharacterName"

# Generate printable sheet
dotnet run --project LoreForge -- generate-sheet "CharacterName" output.pdf
```

## Features
- **Multi-Column Flow Grid**: Snap user-designed modules onto 2 or 3-column grids, flowing vertically across pages
- **The Schema Forge**: Dark-themed console for creating custom field variables (String, Int, BlockText) without gaming system constraints
- **Cyber-Chronicle Entry Mode**: Distraction-free data input wizard with live print-preview rendering
- **Template Compilation**: Built-in engine for compiling multi-page printable documents with enforced physical page breaks
- **JSON Storage**: Separate JSON files for templates and character data profiles
- **Windows Native**: Optimized for Windows 11 with WPF and .NET 9

## Tech Stack
- **Language**: C#
- **Framework**: .NET 9 / WPF
- **Platform**: Windows 11 Native desktop
- **Storage**: JSON (local, human-readable)
- **Document Format**: FixedDocument/WPF FlowDocument (8.5" x 11" Letter)
- **Build**: Visual Studio, .NET CLI

## Contributing
Contributions are welcome! Please fork this repository and submit pull requests. For major changes, please open an issue first to discuss what you'd like to change.

## License
MIT

## Credits
Based on character sheet compilation concepts from TTRPG tools and procedural content generation systems.