There's some hooks that you don't really want to touch to keep the functionality of the predicted entity base, so here we will only cover the ones that are supposed to be overridden.

### ENT:OnAttach( ply , forced )
Called when this entity is finally attached to a player, you should use this function to prepare your variables for player use, of course, you want to keep the ones that should be persistent across players intact ( such as the fuel or ammo ).

The default behavior of this function is to do nothing.

### ENT:CanEditKey( ply , val , editor )
