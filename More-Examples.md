## Example Manifest File
    <?xml version="1.0" encoding="utf-8"?>
    <manifest>
        <!--Character definition files to be included on launch -->
        <defs-characters>
        </defs-characters>
    
        <!--Item definition files to be included on launch -->
        <defs-items>
        <itemList file="items/Scenery.xml" />
        </defs-items>
    
        <!--World generation definition files to be included on launch -->
        <defs-chunks>
        <chunkList file="chunks/Rooms.xml" />
        </defs-chunks>
    </manifest>

## Example Pawn Defenition File
<?xml version="1.0" encoding="utf-8"?>
    <items>
        <!-- Define basic floor -->
        <item>
            <name>Floor</name>
            <item-type>scenery</item-type>
    
            <width>1</width>
            <height>1</height>
    
            <tint R="120" G="120" B="120" />
            <texture-path>scenery/floors/floor01.png</texture-path>
    
            <collision-enabled>false</collision-enabled>
        </item>
    
        <!-- Define basic wall -->
        <item>
            <name>Wall</name>
            <item-type>scenery</item-type>
    
            <width>1</width>
            <height>1</height>
    
            <tint R="60" G="60" B="60" />
            <texture-path>scenery/walls/wall0.png</texture-path>
    
            <collision-enabled>true</collision-enabled>
            <collision-static>true</collision-static>
        </item>
    </items>


## Example Chunk Defenition File
    <?xml version="1.0" encoding="utf-8"?>
    <chunks>
        <!-- Define a basic room chunk to be placed in a generated world -->
        <chunk>
            <name>Basic_Room</name>
    
            <chunk-size>small</chunk-size>
            <chunk-type>room</chunk-type>
            <chunk-width>6</chunk-width>
            <chunk-height>6</chunk-height>
    
            <loot-points>2</loot-points>
            <loot-type>common</loot-type>
    
    
            <!-- Define the tiles/pawn contents of this chunk -->
            <tiles>
                <tile x="0" y="0">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="0">
                    <pawn def="Wall"/>
                </tile>
                <tile x="2" y="0">
                    <pawn def="Wall"/>
                </tile>
                <tile x="3" y="0">
                    <pawn def="Wall"/>
                </tile>
                <tile x="4" y="0">
                    <pawn def="Wall"/>
                </tile>
                <tile x="5" y="0">
                    <pawn def="Wall"/>
                </tile>
    
                <tile x="0" y="1">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="1">
                    <pawn def="Floor"/>
                </tile>
                <tile x="2" y="1">
                    <pawn def="Floor"/>
                </tile>
                <tile x="3" y="1">
                    <pawn def="Floor"/>
                </tile>
                <tile x="4" y="1">
                    <pawn def="Floor"/>
                </tile>
                <tile x="5" y="1">
                    <pawn def="Wall"/>
                </tile>
    
    
                <tile x="0" y="2">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="2">
                    <pawn def="Floor"/>
                </tile>
                <tile x="2" y="2">
                    <pawn def="Floor"/>
                </tile>
                <tile x="3" y="2">
                    <pawn def="Floor"/>
                </tile>
                <tile x="4" y="2">
                    <pawn def="Floor"/>
                </tile>
                <tile x="5" y="2">
                    <pawn def="Wall"/>
                </tile>
    
                <tile x="0" y="3">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="3">
                    <pawn def="Floor"/>
                </tile>
                <tile x="2" y="3">
                    <pawn def="Floor"/>
                </tile>
                <tile x="3" y="3">
                    <pawn def="Floor"/>
                </tile>
                <tile x="4" y="3">
                    <pawn def="Floor"/>
                </tile>
                <tile x="5" y="3">
                    <pawn def="Wall"/>
                </tile>
    
                <tile x="0" y="4">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="4">
                    <pawn def="Floor"/>
                </tile>
                <tile x="2" y="4">
                    <pawn def="Floor"/>
                </tile>
                <tile x="3" y="4">
                    <pawn def="Floor"/>
                </tile>
                <tile x="4" y="4">
                    <pawn def="Floor"/>
                </tile>
                <tile x="5" y="4">
                    <pawn def="Wall"/>
                </tile>
    
                <tile x="0" y="5">
                    <pawn def="Wall"/>
                </tile>
                <tile x="1" y="5">
                    <pawn def="Wall"/>
                </tile>
                <tile x="2" y="5">
                    <pawn def="Wall"/>
                </tile>
                <tile x="3" y="5">
                    <pawn def="Wall"/>
                </tile>
                <tile x="4" y="5">
                    <pawn def="Wall"/>
                </tile>
                <tile x="5" y="5">
                    <pawn def="Wall"/>
                </tile>
            </tiles>
    
        </chunk>
    </chunks>