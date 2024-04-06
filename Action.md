```lua
local action = Action()

function action.onUse(player, item, fromPos, target, toPos, isHotkey)
	return true
end

--action:id(ids)
--action:aid(aids)
--action:uid(uids)
--action:allowFarUse(true)
--action:blockWalls(true)
--action:checkFloor(true)
action:register()
```