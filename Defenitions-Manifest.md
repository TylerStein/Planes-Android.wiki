**The Defenitions Manifest is an XML file found directly under `main/assets/defs/` which lists the files that should be examined for pawns and chunks to be loaded to the cache at launch.**

Example DefenitionsManifest.xml

    <?xml version="1.0" encoding="utf-8"?>
    <manifest>
        <!--Item definition files to be included on launch -->
        <defs-items>
            <itemList file="items/Scenery.xml" />
        </defs-items>
    
        <!--World generation definition files to be included on launch -->
        <defs-chunks>
            <chunkList file="chunks/Rooms.xml" />
        </defs-chunks>
    </manifest>

### Item Defs
The manifest begins and ends the item definition list with the `<defs-items>` tag. Each def file can define multiple pawns, but only needs to be listed once. To add a pawn def file, add a line with the `<itemList>` tag and fill out the `file` attribute with a location relative to `main/assets/defs`.

### Chunk Defs
Similar to Item definition , Chunk defs begin and end with a `<defs-chunks> tag. Each def file can define multiple chunks, but only needs to be listed once. To add a chunk def file, add a line with the `<chunkList>` tag and fill out the `file` attribute with a location relative to `main/assets/defs`.

### Now that the manifest has been made, [fill it out with some item and chunk defenitions](https://github.com/TylerStein/Planes-Android/wiki/Defenition-Properties)