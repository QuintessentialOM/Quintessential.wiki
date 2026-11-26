## Part

```jsonc
{
    "Id": "om:arm",
    // -- mandatory
    // The id of the parts type.

    "IsFixed": false,
    // -- optional, defaults to false
    // Fixed parts can't be moved or edited in game.

    "Pos": { "Q": 0, "R": 1 },
    // -- mandatory
    "Length": 2,
    // -- optional, defaults to 1
    "Rotation": 0,
    // -- optional, defaults to 0
    "IOIndex": 0,
    // -- optional, defaults to 0
    "ProgramIndex": 0,
    // -- optional, defaults to 0
    "ConduitId": 0,
    // -- optional, defaults to 0

    "Program": {
        // -- optional, defaults to empty
        // The instructions for the part by index. ( starting from 0 )
        "0": "om:grab",
        "1": "om:rotate_right",
        "2": "om:halt"
    },

    "Track": [
        // -- optional, defaults to empty
        // Tiles for a track.
        { "Q": 0, "R": 0 },
        { "Q": 0, "R": 1 },
    ],

    "Components": {}
    // -- optional, defaults to empty
    // Part components by id.
}
```