## Formats

Creating campaigns and journal puzzle packs is supported via a data based approach.

Some of these are also available as json [schemas](<https://github.com/QuintessentialOM/QuintessentialSchemas>).

### Folder structure

Here is the basic folder structure that your mod should follow.

```
ModFolder
├── modMeta.jsonc
├── Content
│   ├── lang
│   └── vignettes
└── Puzzles
```
The `Puzzles` folder contains all puzzle, campaign and journal definitions.<br/>
The `lang` folder should contain the localization file ( `en.jsonc` for English ) with most text short text.<br/>
The `vignettes` folder is for the narrative conversations, letters, and cutscenes.

For the lang file see [Localization](Localization), while the other formats are detailed down below.


## Puzzle definitions

The foundation of the game is puzzle, therefore its definition has many options, but don't be intimidated,<br/>
these puzzles can also be created with the in-game puzzle editor.<br/>
You can find all such created puzzles in the games save directory.<br/>
( On windows it's `Documents/My Games/Opus Magnum/Modded` )

Puzzles can be saved in multiple ways for easy edition the json or jsonc format is preferred. ( jsonc is json with comments. )<br/>
You can easily make any puzzle currently not saved as a json file into one by adding a name for one of the molecules,<br/>
or ticking a custom modded permission.<br/>

> [!TIP]
> You can see the puzzle id of each puzzle in the editor by holding Shift.

> [!TIP]
> You can dump and inspect all vanilla puzzles from the settings of Quintessential UI.

The following fields are available on a puzzle:
See the fields available for puzzles at [Puzzle](Puzzle).

## Campaign definitions

To create a campaign this add the `my_campaign.campaign.jsonc` file to the `Puzzles` folder.<br/>
All puzzles referenced by the campaign file must be added next to the campaign file.

See the fields available for campaigns at [Campaign](Campaign).

## Journal definitions

Similarly to campaigns you can add a journal by adding a file named `my_journal.journal.jsonc` to the `Puzzles` folder.<br/>
All puzzles referenced by the journal file must be added next to the journal file.

See the fields available for journals at [Journal](Journal).

## Unlock Requirements

Campaign Items and Chapters can have requirements to unlock them.

Here are all types of UnlockRequirements:
* Single&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Unlocks after the given puzzle is solved.
* Many&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&hairsp;&hairsp;Unlocks after the given puzzles are solved.
* SomeOfMany&emsp;&emsp;&ensp;&hairsp;Unlocks after a given amount of puzzles are solved from the specified ones.
* PuzzlesComplete&emsp;&hairsp;Unlocks after a given amount of puzzles are solved from the chapter of the puzzle.
* Never
* Nothing
* Custom&emsp;&emsp;&emsp;&emsp;&emsp;&hairsp;&hairsp;For code mods, anything you want!

You need to The following fields:
* `Type`, the type of UnlockRequirement you want.
* `Id` for:
  * Single
* `Ids` for:
  * Many
  * SomeOfMany
* `Amount` for:
  * SomeOfMany
  * PuzzlesComplete

Example:
```jsonc
"UnlockRequirement": {
  "Type": "Single",
  "Id": "drm-doc-epilogue"
},
```

## Documents

Documents can be added to campaign items for the purpose of creating letters.<br/>
When you open a letter with a document you can press `F3` to turn on document recording mode.<br/>
If you make edits to the document in the campaign file while in recording mode the in-game document will also get updated.

> [!NOTE]
> Be sure to make edits to the campaign file in the `Mods` folder to use recording mode. 

Recording mode is also quite prone to crashes.

See the fields available for journals at [Document](Document).

## Vignettes

There are 3 types of vignettes:
* StoryPanel
* Cutscene
* Letter

They all have slightly different formats, so they're listed separately.

In general vignettes must be named as `campaign_item_id.country_code.txt`.<br/>
For example: `my_campaign_item_id.en.txt`

### StoryPanel

Story panel vignettes are the ones displayed in the side for puzzles.

Their basic format is:
```txt
Portrait (Sub): The line the portrait says.
OtherPortrait: Some other line.
Portrait (Sub): Even more lore/boring text.

-----------

OtherPortrait: Did you know that the weird line above marks a story panel boundary?
Portrait (Sub): Uh... no. What does that mean?
OtherPortrait: For puzzles there should only be one boundary.
OtherPortrait: Everything after it will only be shown once the puzzle is cleared.
Portrait (Sub): Neat!
```

Another option here is to have a page format, similarly to the appendix puzzles.

```txt
[DO NOT PARSE]

Page header number.

#Title

#This here is some really important lore!
```

### Cutscene

Cutscene vignettes should have 3 extra lines above the rest.
* Background:&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;The path of the background for the cutscene.
* Title:&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&hairsp;&hairsp;&hairsp;The location title of the cutscene.
* Portraits:&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&hairsp;The list of portraits the cutscene starts with.

In addition to text lines there can be events:
* Enter, Portrait&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&hairsp;The specified portrait enters the scene.
* Exit, Portrait&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&hairsp;&hairsp;&hairsp;The specified portrait exits the scene.
* Change, PortraitFrom, PortraitTo&emsp;&ensp;The specified portrait gets turned into the other one.


Their basic format is:
```txt
Background: textures/my_campaign/cinematic/backgrounds/interdimensional_library
Title: Interdimensional Library
Portraits: Anataeus, Concordia (Shabby)

Anataeus: Hi! I'm Anataeus!
Concordia (Shabby): By! I'm Concordia!
Action: Exit, Concordia
Anataeus: Where did Concordia go?
Action: Enter, Concordia
Concordia (Shabby): I was here the whole time.
Action: Change, Anataeus, Concordia
Concordia: Wait what!?
Action: Change, Concordia (Shabby), Anataeus
Anataeus: See? You are me, I am you.
```

### Letter

Letter vignettes contain the text that gets split by section for letters.<br/>
The `#` separates each section.

```txt
[DO NOT PARSE]

This is section 0

#Section 1 here!

Still section 1.

#Hey, _this text is italic!_

*This text is bold.*

#Lorem ipsum dolor sit amet, ...
```