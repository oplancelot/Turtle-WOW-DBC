# Turtle WoW DBC Export

This repository contains exported DBC (Database Client) files and their JSON conversions from Turtle WoW.

## Version

- **Game Version**: Classic 1.12.1 (Build 5875)
- **Server**: Turtle WoW

> [!NOTE]
> Additional MPQ files will be added as needed in the future.

## Export Process

### 1. MPQ to DBC

DBC files were extracted from MPQ archives using **[Ladik's MPQ Editor](http://www.zezula.net/en/mpq/download.html)**.

**Steps:**

1. Open the Turtle WoW MPQ file in Ladik's MPQ Editor
2. Navigate to the `DBFilesClient` directory
3. Extract all `.dbc` files

### 2. DBC to JSON

DBC files were converted to JSON format using **[WDBX Editor](https://github.com/WowDevTools/WDBXEditor)**.

**Steps:**

1. Open the DBC file in WDBX Editor
2. Export as JSON format

## Directory Structure

```
Turtle-WOW-DBC/
└── dbc.MPQ/
    ├── (attributes)
    ├── (listfile)
    └── DBFilesClient/
        ├── *.dbc          # Binary DBC files
        └── *.json         # JSON conversions
```

## Available DBC Tables

This repository includes 261 DBC files covering various game data:

### Character & Customization

- `CharBaseInfo`, `CharHairGeosets`, `CharHairTextures`, `CharSections`
- `CharStartOutfit`, `CharVariations`, `CharacterFacialHairStyles`
- `ChrClasses`, `ChrRaces`

### Items & Equipment

- `ItemClass`, `ItemDisplayInfo`, `ItemGroupSounds`, `ItemPetFood`
- `ItemRandomProperties`, `ItemSet`, `ItemSubClass`, `ItemVisuals`

### Creatures & NPCs

- `CreatureDisplayInfo`, `CreatureDisplayInfoExtra`, `CreatureFamily`
- `CreatureModelData`, `CreatureSoundData`, `CreatureType`

### Spells & Abilities

- `Spell`, `SpellCastTimes`, `SpellDuration`, `SpellRadius`, `SpellRange`
- `SpellIcon`, `SpellItemEnchantment`, `SpellVisual`, `SpellVisualKit`

### World & Maps

- `Map`, `WorldMapArea`, `WorldMapContinent`, `WorldMapOverlay`
- `AreaTable`, `AreaTrigger`, `ZoneMusic`, `ZoneIntroMusicTable`

### Sounds & Audio

- `SoundEntries`, `SoundAmbience`, `SoundWaterType`, `UISoundLookups`

### Skills & Talents

- `SkillLine`, `SkillLineAbility`, `SkillTiers`, `Talent`, `TalentTab`

### Game Objects

- `GameObjectDisplayInfo`, `GroundEffectDoodad`, `GroundEffectTexture`

### And many more...

## Tools Used

| Tool                   | Purpose                             | Download                                                                       |
| ---------------------- | ----------------------------------- | ------------------------------------------------------------------------------ |
| **Ladik's MPQ Editor** | Extract DBC files from MPQ archives | [HiveWorkshop](https://www.hiveworkshop.com/threads/ladiks-mpq-editor.249562/) |
| **WDBX Editor**        | Convert DBC to JSON format          | [GitHub Releases](https://github.com/WowDevTools/WDBXEditor/releases)          |

## Usage

### Reading DBC Files

- Use WDBX Editor or any DBC parsing library for your programming language
- DBC files are binary format containing game database tables

### Reading JSON Files

- JSON files are human-readable and can be parsed with any JSON library
- Structure mirrors the original DBC schema

## Data Format

Each DBC file contains structured game data in a binary format. The JSON exports preserve:

- Column names and data types
- All rows and records
- Relationships and foreign keys (as numeric IDs)

## Notes

- ⚠️ Only **Classic 1.12.1 (Build 5875)** data is included
- Not all DBC files have been converted to JSON (only selected ones)
- Some DBC files may be Turtle WoW-specific or modified from retail Classic

## License

This data is extracted from Turtle WoW game files for research and development purposes.
All rights to the original content belong to Turtle WoW and Blizzard Entertainment.

## Contributing

If you'd like to add more JSON conversions or update existing files, feel free to submit a pull request.

## Related Resources

- [Turtle WoW Website](https://turtle-wow.org/)
- [WoW.tools Database Explorer](https://wow.tools/dbc/)
- [WoWDev Wiki](https://wowdev.wiki/)
