## Campaign

```jsonc
{
    "Title": "my_campaign.title",
    // -- mandatory
    // Translation key for the camapign title.

    "SingleScreen": false,
    // -- optional, defaults to false
    // Show all chapters on a single screen.

    "PuzzleIcon": "textures/my_campaign/puzzle_select/puzzle_icon",
    "PuzzleIconSmall": "textures/my_campaign/puzzle_select/puzzle_icon_small",
    "TutorialIcon": "textures/my_campaign/puzzle_select/tutorial_icon",
    "TutorialIconSmall": "textures/my_campaign/puzzle_select/tutorial_icon_small",
    "SolitaireIcon": "textures/my_campaign/puzzle_select/solitaire_icon",
    "SolitaireIconSmall": "textures/my_campaign/puzzle_select/solitaire_icon_small",
    // -- optional
    // The paths for the campaign wide puzzle/tutorial/solitaire icons.

    "SolitaireType": "Normal",
    // -- optional, defaults to Normal
    // The type of solitaire to be used in this campaign: Normal, Quintessence, Colvan

    "Chapters": [
        // -- mandatory
        {
            "Title": "my_campaign.chapters.1.title",
            "Name": "my_campaign.chapters.1.name",
            "Location": "my_campaign.chapters.1.location",
            // -- mandatory
            // Translation keys for the chapter.

            "UnlockRequirement": null,
            // -- optional, defaults to null, vanilla behaviour
            // See UnlockRequirements in Formats for more info

            "Background": "textures/my_campaign/puzzle_select/chapters/1/background",
            "LockedIcon": "textures/my_campaign/puzzle_select/chapters/1/locked_icon",
            "UnlockedIcon": "textures/my_campaign/puzzle_select/chapters/1/unlocked_icon",
            "HoverIcon": "textures/my_campaign/puzzle_select/chapters/1/hover_icon",
            "GemIcon": "textures/my_campaign/puzzle_select/chapters/1/gem_icon",
            // -- optional, defaults to the given textures for the vanilla campaign.
            // The paths for the chapter textures and selection buttons.

            "ButtonOffset": { "X": 0, "Y": 0 },
            // -- optional, defaults to the given position for the vanilla campaign.
            // The offset for the click able are on the chapter select wheel.

            "Aligment": "Right",
            // -- optional, defaults to Right
            // The aligment of the chapter. Can be: Left, Right, Center

            "Items": [
                // -- mandatory
                {
                    "Id": "my_campaign_item_id",
                    // -- mandatory
                    // The Id of the specific campaign item,

                    "Name": "my_campaign.items.item_id.name",
                    // -- mandatory
                    // Translation key for the item.

                    "Type": "Puzzle",
                    // -- mandatory
                    // The type of item.
                    // The valid options are: Puzzle, Cutscene, Letter, Solitaire

                    "Puzzle": "my_campaign_really_cool_puzzle",
                    // The id of the puzzle to add to this item.
                    // The file for the puzzle `my_campaign_really_cool_puzzle.puzzle.json`
                    // must be placed in the same foder as the campaign file.

                    "UnlockRequirement": "Nothing",
                    // -- optional, defaults to Nothing
                    // See UnlockRequirements in Formats for more info,

                    "Vignette": false,
                    // -- optional, defaults to true
                    // Set to false if you don't want this item to have a vignette.
                    // If you don't set this to false you must add a vignette with the same
                    // name as the item id.

                    "Music": "music/Solving3",
                    "Fanfare": "sounds/fanfare_solving3",
                    // -- optional, defaults to solving3

                    "IconSmall": "textures/my_campaign/puzzle_select/special_small",
                    "Icon": "textures/my_campaign/puzzle_select/special",
                    // -- optional, defaults to the icons defined on the campaign

                    "Document": {
                        // -- optional, should be set for letters.
                        // See Document in Formats for more info,
                    },

                    "Components": {}
                    // -- optional, defaults to empty
                    // CampaignItem components by id.
                }
            ],

            "Components": {}
            // -- optional, defaults to empty
            // Chapter components by id.
        }
    ],

    "Components": {}
    // -- optional, defaults to empty
    // Campaign components by id.
}
```