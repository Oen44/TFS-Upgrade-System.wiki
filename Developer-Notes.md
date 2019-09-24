## Developer Notes
Items from Quests, NPCs or any source other than monster loot won't have Item Level set.
There are functions to help you overcome this issue.
```lua
-- Set Item Level = item_level
-- Calculate additonal iLvl from base stats = true
item:setItemLevel(item_level, true)

-- Roll random rarity
item:rollRarity()

-- Set rarity
-- rarity = COMMON, RARE, EPIC, LEGENDARY
item:setRarity(rarity)

-- Check if item is unique
item:isUnique()

-- Check if item is mirrored
item:isMirrored()

-- Check if item can have Item Level AND is upgradable by crystals
item:getType():isUpgradable()

-- Check if item can have Item Level
item:getType():canHaveItemLevel()

-- Calculate item level based on MonsterType
-- Returns number >= 1
calculateItemLevel(MonsterType)
```