Here's a quick-and-dirty reference for the currently supported content types and subtypes for Kdly Content!

`<>` indicate a required value, `[]` indicate an optional value.


### Blocks
```kdl
block <block name: str> { //register a block
    type <block generator type: str> //see below
    settings [copy=<block ID: str>] {
        //every node type in here is optional
        noCollision //will have no collision box
        nonOpaque //will not block light
        slipperiness <slipperiness: num> //adjusts how slippery like ice
        velocityMultiplier <multiplier: num> //adjusts movement speed like soul sand
        jumpVelocityMultiplier <multiplier: num> //adjusts jump height like honey
        sounds <sound family: str> //sets sound events the block makes - see Named Properties for values
        luminance <luminance: num> //sets how much light the block gives off
        strength <strength: num> [<resistance: num>] //add resistance to have different hardness/resistance
        hardness <hardness: num> //only sets block break hardness
        resistance <resistance: num>  //only sets block blast resistance
        breakInstantly //will break in a single punch like flowers
        ticksRandomly [enable: bool, default true] //will have random ticking, necessary for some mods' extra custom block types
        dynamicBounds [enable: bool, default true]  //will have dynamic collision, necessary for some mods' extra custom block types
        dropsNothing //will not roll a loot table when broken
        dropsLike <block ID: str> //will roll the loot table for the given block when broken
        drops <loot table ID: str> //will roll the given loot table when broken
        lavaIgnitable [enable: bool, default true] //can be set on fire by nearby lava
        liquid [enable: bool, default true] //is treated as a liquid
        solid [enable: bool, default true] //is treated as a solid
        nonSolid [enable: bool, default true] //is treated as a non-solid
        air //treats the block as if it's air
        requiresTool [enable: bool, default true] //block must be mined with a tool (set by tags) to be broken
        pistonBehavior <behavior: str> //piston behavior - must be "push", "destroy", "block", or "push_only"
        offsetType <type: str> //model offset within block - must be "none", "xz", or "xyz"
        disableParticlesOnBreak //will not show particles when broken
        instrument <instrument: str> //what instrument a note block will play when placed above this block (or has a mob head on it) - see Named Properties for values
        replaceable [enable: bool, default true] //can be replaced by placing another block
        opaque [enable: bool, default true] //will not let light through
        mapColor <map color: str> //sets the color this shows up as on a map - see Named Properties for values
        collidable <collidable: bool> //whether players can collide with this block
    }
    item [group=<group ID: str>] //children to this node are parsed as item settings (see below)
    renderLayer <render layer name: str> //sets which render layer this is on: solid, cutout, cutout_mipped, or translucent
}
```

### Items
```kdl
item <item name: str> { //register an item
    type <item generator type: str> //see below
    group <item group: str> //sets the item group this appears in
    settings {
        maxCount <max count: num> //sets how many items fit in this stack (incompatible with maxDamage)
        maxDamage <max damage: num> //sets how many hits of durability the item can take before breaking
        recipeRemainder <item ID: str> //sets what this item turns into when used in a crafting recipe
        rarity <rarity: str> //common, uncommon, rare, or epic
        fireproof //sets as fireproof like netherite
        equipmentSlot <equipment slot: str> //sets which slot this item fits in: head, chest, legs, or feet
        food { //marks as edible
            hunger <hunger: num> //how much hunger it restores
            saturation <saturation: num> //what portion of saturation it restores
            meat //marks as meat (dog-edible)
            alwaysEdible //can eat any time like golden apple
            snack //takes less time to eat like berries
            statusEffect <status effect ID: str> { //has a chance to apply a status effect when eaten
                chance <chance: num> //chance the effect will apply
                duration <duration: num> //how long the effect will last
                amplifier <amplifier: num> //the amplifier of the effect
                ambient <ambient: bool> //whether the effect is counted as ambient like a beacon
                showParticles <show particles: bool> //whether you should have particles around you
                showIcon <show icon: bool> //whether you should see the effect icon in your HUD
            }
        }
    }
}
```

### Tool Materials
```kdl
toolMaterial <tool material name: str> { //create a new tool material
    maxDamage <max damage: num> //how many uses the tool gets before it breaks
    miningSpeed <speed: num> //how quickly the tool mines
    baseAttackDamage <damage: num> //how much damage the tools do before type modifiers
    miningLevel <level: num> //the mining level for the tool
    enchantability <enchantability: num> //chance of getting good enchants
    repairIngredient [<item id: str> ...] [tag=<tag name: str>] //items or tag used in an anvil to fix
}
```

### Armor Materials
```kdl
armorMaterial <armor material name: str> { //create a new armor material
    durabilityMultiplier <multiplier: num> //multiplies by 11 for head, 16 for chest, 15 for legs, 11 for feet
    durability { //manually set each piece's max damage instead of durabilityMultiplier
        helmet <durability: num> //helmet's max damage
        chestplate <durability: num> //chestplate's max damage
        leggings <durability: num> //leggings' max damage
        boots <durability: num> //boots' max damage
    }
    protection { //armor points given for each piece
        helmet <protection: num> //helmet's protection
        chestplate <protection: num> //chestplate's protection
        leggings <protection: num> //leggings' protection
        boots <protection: num> //boots' protection
    }
    toughness <toughness: num> //armor's armor toughness
    resistance <resistance: num> //armor's knockback resistance
    enchantability <enchantability: num> //chance of getting good enchants
    equipSound <sound event ID: str> //sound played when armor equipped
    repairIngredient [<item id: str> ...] [tag=<tag name: str>] //items or tag used in an anvil to fix
}
```

### Require
```kdl
require mod=<mod ID: str> { //will only load items inside if the specified mod is loaded
    //put other top-level nodes in here
}
```

## Generator Types

Blocks and Items have generator types to make different forms of each so you can do complex things not possible with a data language like kdl. Types can have custom properties as children of the `type` node.

### Block Generator Types

- `standard`: a regular full-cube block with no properties
- `slab`: a half-slab
- `stairs`: stairs (**requires custom properties**)
```kdl
type "stairs" {
    parent <parent block ID: str> //required for stairs to inherit logic from their parent
}
```
- `wall`: wall
- `custom`: custom block (**requires custom properties**)
```kdl
type "custom" { //all child nodes are optional
    properties { //add custom blockstate properties with pre-implemented logic
        waterloggable //block will be waterloggable
        rotation type=<rotation type: str> placement=<placement rule: str> //block will be orientable in some way
    }
    shape { //set custom collision shape
        box minX=<min x: num> minY=<min y: num> minZ=<min z: num> maxX=<max x: num> maxY=<max y: num> maxZ=<max z: num> //adds a box to shape
    }
    functions { //call mcfunctions when block is interacted with
        placed <function ID: str> //called when block is placed
        broken <function ID: str> //called when block is broken by player
        removed <function ID: str> //called when block is removed by any means
        used <function ID: str> //called when block is right-clicked
        punched <function ID: str> //called when block is left-clicked
        shot <function ID: str> //called when block is hit with a projectile
        powered <function ID: str> //called when the block is powered (not on place)
        unpowered <function ID: str> //called when the block is unpowered (not on place)
    }
}
```

### Item Generator Types

- `standard`: standard item
- `pickaxe`, `axe`, `shovel`, `how`, or `sword`: tool of the specified type (**requires custom properties**)
```kdl
type <tool type: str> { //any of the tool types listed above
    material <material ID: str> //the material of the tool
    attackDamge <damage: num> //how much damage the tool does
    attackSpeed <speed: num> //how quickly/slowly the tool gets swung
}
```
- `armor`: armor piece (**requires custom properties**)
```kdl
type "armor" {
    material <material ID: str> //the material of the armor
    equipmentSlot <slot: str> //the slot this armor fits in: head, chest, legs, or feet
}
```