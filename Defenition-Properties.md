When defining items, characters, or chunks of any sort, specific details about these things are supplied via XML tags 
representing availible defenition properties. These properties are as follows:

Example - Wall Scenery Item Defenition:

    <defs>
        <item>
            <name>Wall</name>
            <item-type>scenery</item-type>

            <width>1</width>
            <height>1</height>

            <tint>#cccccc</tint>
            <texture-path>scenery/walls/wall0.png</texture-path>

            <collision-enabled>true</collision-enabled>
            <collision-static>true</collision-static>
        </item>
    </defs>


### All
* `<name>` The name of the defined thing, applies to all defenition types [string]

### Items
* `<item-type>` The type of item this is supposed to be. [scenery|container|gear|misc]

* `<width>` The world-tile width of this object when seen on the map. [int]
* `<height>` The world-tile height of this object when seen on the map. [int]

* `<tint>` The color tint or color texture for this object when displayed on the map. [hex]
* `<texture-path>` The relative path leading to a texture file representing this item on the map. [string] 

* `<collision-enabled>` Set wether this object should collide with things. [true|false] 
* `<collision-static>` Set wether this object can be moved by collisions. [true|false] 

### Characters
* `<ai_type>` The AI behavior type, as defined by AI behavior defenitions. [Unimplemented]

### Chunks
* `<size>` The size of this chunk for placement descisions. [small|medium|large|huge]
* `<chunk-type>` The type of area this chunk represents. [room|corridor]
* `<loot-type>` The type of loot to be commonly found in this area [none|rubbish|common|uncommon|rare|legendary]
* `<loot-points>` The number of containers to be filled with loot in this chunk [int]

### Chunks - Tiles
* `<tile>` A tag surrounding the defenition of a tile's contents within a chunk defenition.
* * `x` The attribute defining the X location of this tile. [int]
* * `y` The attribute defining the Y location of this tile. [int]

### Chunks - Pawn
* `<pawn>` A tag stating the inclusion of an instance of the given pawn defenition
* * `def` The attribute pointing to the defenition file to load on to this tile. [string]
* * `lootPoint` Optional attribute dictating wether this pawn should be used for loot spawn [true|false]
