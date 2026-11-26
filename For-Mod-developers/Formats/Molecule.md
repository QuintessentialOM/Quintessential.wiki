## Molecule

```jsonc
{
    "Name": "my_campaign.molecules.1",
    // -- optional, defaults to none
    // A localization key for the name of the molecule.

    "Atoms": {
        // -- optional, defaults to empty
        // The atoms in the molecule by position.
        
        "0,0": {
            "Type": "om:salt",
            // -- mandatory
            // The type of the atom at the specified Q,R position.

            "Components": {}
            // -- optional, defaults to empty
            // Atom components by id.
            // The format for these is defined by the mod adding them.
        }
    },
    "Bonds": [
        // -- optional, defaults to empty
        // The bonds in the molecule.
        {
            "Types": [
                "om:standard"
            ],
            // The bond types between the provided position
            // -- mandatory
            "Pos1": { "Q": 0, "R": 0 },
            "Pos2": { "Q": 1, "R": 0 },
            // -- mandatory
            
            "Components": {}
            // -- optional, defaults to empty
            // Bond components by id.
            // The format for these is defined by the mod adding them.
        }
    ],

    "Components": {}
    // -- optional, defaults to empty
    // Molecule components by id.
    // The format for these is defined by the mod adding them.
}
```