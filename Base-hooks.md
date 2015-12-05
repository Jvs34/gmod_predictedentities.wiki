There's some hooks that you don't really want to touch to keep the functionality of the predicted entity base, so here we will only cover the ones that are supposed to be overridden.

### ENT:OnAttach( ply , forced ) :large_blue_circle: 
Called when this entity is finally attached to a player, you should use this function to prepare your variables for player use, of course, you want to keep the ones that should be persistent across players intact ( such as the fuel or ammo ).

**The default behavior of this function is to do nothing.**

### ENT:OnDrop( ply , forced ) :large_blue_circle: 
Called when this entity is finally dropped from a player, you should reset your per-player variables here.

In the case of the jetpack, the entity keeps flying when the player dies while using it or if it was a forced drop.

**The default behavior of this function is to do nothing.**

### ENT:CanPlayerEditVariable( ply , key , val , editor ) :large_blue_circle: 
Called when the player wants to edit any datatable variable ( that are exposed, of course ) with sandbox's edit menu.
Key and Val arguments are both strings, and editor is the table that was assigned during DefineNWVar ( if there was one ).

You can return false to not allow the player to edit the specified key, in case your logic says that is not a valid operation.

**The default behavior of this function is to do nothing.**

### ENT:CanEditKey( ply , val , editor ) :large_blue_circle: 
Same as above, but only called when "Key" is modified, which is the button on the keyboard ( or mouse or gamepad ) that should be pressed to trigger the "InButton".

This function is not called if the button is deemed not allowed in the first place ( used by ENT.KeyAllowedFlags )

**The default behavior of this function is to only allow editing by the owning player or by anyone when not carried.**
