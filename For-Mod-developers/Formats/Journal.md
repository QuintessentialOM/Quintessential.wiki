## Journal

```jsonc
{
    "Title": "my_journal.title",
    // -- mandatory
    // Translation key for the journal title.

    "Background": "textures/my_journal/background",
    "BackgroundSmall": "textures/my_journal/background_small",
    // -- optional

    "Volumes": [
        // -- mandatory
        {
            "IssueName": "my_journal.volumes.1.name",
            "FlavorText": "my_campaign.volumes.1.flavor",
            // -- mandatory
            // Translation keys for the volume.

            "Puzzles": [
                // -- mandatory, must have 5 puzzles
                // The file for the puzzle `my_campaign_really_cool_puzzle_1.puzzle.json`
                // must be placed in the same foder as the journal file.
                "my_campaign_really_cool_puzzle_1",
                "my_campaign_really_cool_puzzle_2",
                "my_campaign_really_cool_puzzle_3",
                "my_campaign_really_cool_puzzle_4",
                "my_campaign_really_cool_puzzle_5",
            ],

            "Components": {}
            // -- optional, defaults to empty
            // Chapter components by id.
        }
    ],

    "Components": {}
    // -- optional, defaults to empty
    // Journal components by id.
}
```