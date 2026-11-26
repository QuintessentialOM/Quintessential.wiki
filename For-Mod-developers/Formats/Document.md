## Document

```jsonc
{
    "Items": [
        // -- optional, defaults to empty
        // The list of objects to be rendered in sequential order.
        {
            "Texture": "textures/documents/letter_6",
            // -- optional, defaults to none
            // if present the item will be rendered as a texture

            "Section": 0,
            // -- optional, defaults to 0
            // The section from the vignette to render with this item.

            "Offset": { "X": 0, "Y": 0 },
            // -- optional, defaults to 0, 0
            "Color": { "R": 0, "G": 0, "B": 0, "A": 0 },
            // -- optional, defaults to white for textures, and ink black for text.
            "Font": "Cormorant 15",
            // -- optional, defaults to Cormorant 15
            // The font to render the text with.
            // The available fonts are: 
            //  Cinzel 21, Cormorant 11, Cormorant 12.75, Cormorant 15, Cormorant 18, Cormorant 22.5,
            //  Crimson 9.75, Crimson 10.5, Crimson 12, Crimson 13, Crimson 15, Crimson 16.5, Crimson 21,
            //  Reenie 17.25
            "Alignment": "TopLeft",
            // -- optional, defaults to TopLeft
            // The available values are: 
            //  TopLeft, TopEdge, TopRight,
            //  LeftEdge, Center, RightEdge,
            //  BottomLeft, BottomEdge, BottomRight 
            "Spacing": 1.0,
            // -- optional, defaults to 1.0
            // Spacing for the text.
            "LineWidth": 400.0,
            // -- optional, defaults to float.MaxValue
            // Line width for text rendering.
        }
    ] 
}
```