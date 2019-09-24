## Developer Notes
Items from Quests, NPCs or any source other than monster loot won't have Item Level set.
There are functions to help you overcome this issue.
```lua
-- Set Item Level = item_level
-- Calculate additonal iLvl from base stats = true
item:setItemLevel(item_level, true)
```