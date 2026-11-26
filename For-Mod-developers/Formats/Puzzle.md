## Puzzle

```jsonc
{
    "Id": "my_campaign_really_cool_puzzle",
    // -- mandatory
    // The id of the puzzle. This should also dictate the file name. It shoud be named.
    // my_campaign_really_cool_puzzle.puzzle.jsonc for this specific example.

    "Name": "my_campaign.puzzles.cool_puzzle",
    // -- mandatory
    // A localization key for the name of the puzzle.

    "Author": "John Doe",
    // -- optional, defaults to none
    // The author of this puzzle ( the name displayed in the journal. )
    // This string is not localized.

    "Permissions": "CoreTools, Disposal, BaronWheel",
    // -- mandatory
    // Permissions for what vanilla parts & instructions are available for use in the puzzle.
    // Possible values are:
    // Mechanisms:
    //  SimpleArm, MultiArms, PistonArm, Track
    //  AllMechanisms - includes all of the above.
    // Glyphs:
    //  Bonder, Unbonder, SpeedBonder, PrismaBonder, Calcification, Duplication, Projection
    //  Purification, Disposal, Quintessence - includes both, LifeAndDeath - this is Animismus
    //  CoreGlyphs - includes Bonder, Unbonder, SpeedBonder, Calcification
    //  AllGlyphs - includes all of the above.
    //  Rejection, Division, Proliferation
    // Instructions:
    //  PreBasicSymbols, DropSymbol
    //  BasicSymbols - includes all of the above.
    //  ResetSymbol, RepeatSymbol, PivotSymbols.
    // Wheels:
    //  BaronWheel - know as Berlo's wheel, RavariWheel
    // Special:
    //  None
    //  CoreTools - AllMechanisms, CoreGlyphs, and all instructions.

    "CustomPermissions": [
        "my_mod:my_part"
    ],
    // -- optional, defaults to empty
    // The list of modded permissions for this puzzle.

    "Inputs" : [],
    "Outputs": [],
    // -- mandatory ( can be empty )
    // A list of molecules to be the inputs and outputs for the puzzle.
    // See the Molecule format for furter info!

    "OutputMultiplier": 2,
    // -- optional, defaults to 1

    "ProductionInfo": null,
    // -- optional, defaults to null
    // Format detailed below.

    "IsTutorial": false,
    // -- optional, defaults to false

    "Notes": [
        // -- optional, defaults to empty
        // The same notes as the ones rendered for the vanilla tutorial puzzles.
        {
            "RenderMode": "BoardPanel",
            // -- optional, defaults to BoardPanel
            // Values are: ProgramPanel, PartPanel, BoardPanel

            "VisibilityMode": "Always",
            // -- optional, defaults to Always
            // Values are: Always, NoInputOutput

            "Pos": { "X": 0.0, "Y": 0.0},
            // -- mandatory

            "Points": [
                // -- optional, defaults to empty
                // Translation keys for the separate points in the note.
                "my_campaign.puzzles.cool_puzzle.notes.1.1",
                "my_campaign.puzzles.cool_puzzle.notes.1.2",
                "my_campaign.puzzles.cool_puzzle.notes.1.3"
            ]
        }
    ],
    "Highlights": [
        // -- optional, defaults to empty
        // A list of positions to be highlighted.
        { "Q": 2, "R": 0 }
    ],
    "PartLimits": {
        // -- optional, defaults to empty
        // Limits for the usable amount of a part type.
        "om:arm": 1
    },
    "PresetParts": [
        // -- optional, defaults to empty
        // A list of parts to be placed down on puzzle load.
        // Note that parts set here should have IsFixed set to true.
        // See the Part format for furter info!
    ],
    "PresetComponents": {},
    // -- optional, defaults to empty
    // A Solution components to be added to new solutions created for this puzzle.

    "Components": {}
    // -- optional, defaults to empty
    // Puzzle components by id.
}
```

## ProductionInfo

```jsonc
{
    "TightLeft": true,
    "TightRight": true,
    // -- optional, defaults to false

    "Isolation": true,
    // -- optional, defaults to false
    // Whenether inputs and outputs require separate chambers.

    "Chambers": [
        // -- optional, defaults to empty
        {
            "Pos": { "Q": 0, "R": 0 },
            "Name": "Large"
            // The type of the chamber. Valid vanilla values are:
            // Small, SmallWide, SmallWider, Medium, MediumWide, Large 
        }
    ],
    
    "Conduits": [
        // -- optional, defaults to empty
        {
            "Pos1": { "Q": 0, "R": 0 },
            "Pos2": { "Q": 2, "R": 0 },
            "Hexes": [
                { "Q": 0, "R": 0 }
            ]
        }

    ],
    
    "Vial": [
        // -- optional, defaults to empty
        {
            "Pos": { "Q": 4, "R": 3 },
            "TopConnected": false,
            "Textures": [
                {
                    "Primary": "textures/my_campaign/vials/this_vial/full",
                    "Secondary": "textures/my_campaign/vials/this_vial/draining"
                }
            ]
        }
    ],
}
```