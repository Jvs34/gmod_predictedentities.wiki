These are all the _important_ base functions of this entity base, anything created by derived entities will not be listed here.

### :large_orange_diamond: :large_blue_diamond: ENT:DefineNWVar( dttype , dtname , editable , beautifulname , minval , maxval , customelement , filt )

Call this during ENT:SetupDataTables like you normally would, all arguments after dtname are optional.

This will automatically try to fit in the dtvars in the available slots, but always keep in mind that the max dtvars is GMOD_MAXDTVARS (which is usually 32 unless an update shrinks them down)

dttype is the same as the one you would use with ENT:NetworkVar( type , index , name )

editable is a boolean that when true will simply show the element in the edit menu of the entity

minval and maxval are simply arbitrary values that you'll have to check on your own with a custom element, or even in the ENT:CanPlayerEditVariable hook

customelement can allow you to use a different prop edit derma element if you so choose, otherwise a default one will be used instead

beautiful name is just a better name that you can show when the entity needs to be edited

### :large_orange_diamond: :large_blue_diamond: ENT:InstallHook( hookname , handler , iscallback )

Call this during ENT:Initialize(), this will do two things depending on the iscallback argument.

If it's not a callback, hook.Add( hookname, self , handler ) will be called, and the hook will always be checked in case it is removed prematurely (which it might happen on the client)

If it is a callback, self:AddCallback( hookname , handler ) will be used instead just once.

What this does is to allow the entity to have personal hooks that will be removed upon entity deletion.

Of course you still need to check if the arguments of the hook have anything to do with your entity, such as checking if the player passed in the hook is your controller.

### :large_orange_diamond: :large_blue_diamond: ENT:GetControllingPlayer()

Returns the controlling player of this entity, this may or may not be the same as its ENT:GetParent(), since some predicted entities may not actually be parented to the player.

### :large_orange_diamond: :large_blue_diamond: ENT:SetControllingPlayer( ent )
**This is an internal function and you should not call this**

### :large_orange_diamond: :large_blue_diamond: ENT:GetBeingHeld( bool )
Pretty much a shared version of ENT:IsPlayerHolding(), internally used for avoiding enabling prediction when held and used in the jetpack to not apply forces when held.

### :large_orange_diamond: :large_blue_diamond: ENT:SetBeingHeld( bool )
**This is an internal function and you should not call this**

### :large_orange_diamond: :large_blue_diamond: ENT:GetSlotName()
Returns the slotname of this entity, should never be an empty string.

### :large_orange_diamond: :large_blue_diamond: ENT:SetSlotName( string )
Sets the slotname for the entity to use, since this slotname will be saved on ply:SetNWEntity, try not to use something common, even the classname of your entity should be fine.

This should only be called when the entity is not being carried.

### :large_orange_diamond: :large_blue_diamond: ENT:GetNextFire()
Utility accessor, pretty much equivalent to WEAPON:GetNextPrimaryFire()

### :large_orange_diamond: :large_blue_diamond: ENT:SetNextFire( float )
Utility accessor, pretty much equivalent to WEAPON:SetNextPrimaryFire()

### :large_orange_diamond: :large_blue_diamond: ENT:GetInButton()
Returns the IN_ button assigned to trigger this entity.

### :large_orange_diamond: :large_blue_diamond: ENT:SetInButton( int )
Sets the IN_ button assigned to trigger this entity.

### :large_orange_diamond: :large_blue_diamond: ENT:GetKey()
**This is an internal function and you should not call this**

Returns the keyboard/mouse/gamepad button the player/coder assigned to trigger this entity.

### :large_orange_diamond: :large_blue_diamond: ENT:SetKey( int )
Can be called during ENT:Initialize() , however, this is editable by the player with the edit menu, and can be set to a keyboard/mouse/gamepad button

### :large_blue_diamond: ENT:InitPhysics()
Calls the whole chain of functions to initialize the physics, this should only ever be called once during ENT:Initialize(), picking up and dropping the entity will automatically call the rest.

### :large_blue_diamond: ENT:RemovePhysics()
**This is an internal function and you should not call this**

Calls the whole chain of functions to remove the physics, this is automatically called by attaching the entity, so you should never call this on your own.

### :large_blue_diamond: ENT:Attach( ply , forced )
Attaches the entity to the given player, if forced is true, we will force drop this entity from the current owner and attach to the given one

This will fail if the given player already has something occupying the slot
It will also fail if the gamemode or coder of the entity say not to pickup the entity yet, however those checks will be overridden by setting forced to true

### :large_blue_diamond: ENT:Drop( forced )
Drops the entity from the current player (if any)

It will fail if the gamemode or coder don't want the entity to be dropped just yet, however those checks will be overridden by setting forced to true

### :large_blue_diamond: ENT:SendItemMessage( ply , dropped )
**This is an internal function and you should not call this**

Sends a net message to the player to trigger the clientside entity pickup hooks, as to show the message on the hud whether this entity is picked up or dropped.

It also plays a sound.

### :large_orange_diamond: ENT:IsCarriedByLocalPlayer( checkspectator )
Simple wrapper around ENT:IsCarriedBy but automatically fills in LocalPlayer() as the player argument while also passing the checkspectator argument.

### :large_orange_diamond: ENT:ShouldDrawLocalPlayer( checkspectator )
Checks if the LocalPlayer() can be actually drawn or not, does not seem to work all that well when called by spectators.

### :large_orange_diamond: :large_blue_diamond: ENT:IsAttached()
Utility function that checks if the current controlling player is the entity's parent and owner.

### :large_orange_diamond: :large_blue_diamond: ENT:IsCarried()
Utility function that simply checks if the current entity is carried at all, automatically fills in ENT:IsCarriedBy with ENT:GetControllingPlayer()

### :large_orange_diamond: :large_blue_diamond: ENT:IsCarriedBy( ply , checkspectator )
Checks if this entity is currently being carried by the supplied player, in case of checkspectator, it checks who the player is spectating instead

This is very useful for the ENT:InstallHook approach, as we only want to use the hook when the right player is passed to it.

### :large_orange_diamond: :large_blue_diamond: ENT:IsKeyDown( mv )
Checks if the previously assigned button is being held  by the current player or the movedata supplied to it.

### :large_orange_diamond: :large_blue_diamond: ENT:WasKeyPressed( mv )
Checks if the previously assigned button was pressed  by the current player or the movedata supplied to it.

### :large_orange_diamond: :large_blue_diamond: ENT:IsValidButton( btn )
Checks if the supplied button code is valid.

### :large_orange_diamond: :large_blue_diamond: ENT:IsKeyboardButton( btn )
Checks if the supplied button code is valid.

### :large_orange_diamond: :large_blue_diamond: ENT:IsMouseButton( btn )
Checks if the supplied button code is valid.

### :large_orange_diamond: :large_blue_diamond: ENT:IsJoystickButton( btn )
Checks if the supplied button code is valid.

### :large_orange_diamond: :large_blue_diamond: ENT:IsKeyAllowed( btn )
Checks if the supplied button code is allowed by our ENT.KeyAllowedFlags.
This is used internally ENT:HandleCanEditVariable and ENT:HandleButtonBind to handle whether the user can assign that button to the entity and/or use it within the entity itself.

### :large_orange_diamond: :large_blue_diamond: ENT:BackupMoveData( mv )
Utility function that backs up the supplied movedata into a table and clears all the data on the original object, it can then restored by ENT:RestoreMoveData

### :large_orange_diamond: :large_blue_diamond: ENT:RestoreMoveData( mv , sv )
Utility function that restores the table into the supplied movedata.

### :large_orange_diamond: :large_blue_diamond: ENT:GetCustomParentOrigin()
Returns world position and angles of our location when attached to a player.

When this entity is not carried this function will return nothing.

This function is used internally by the ENT:CalcAbsolutePosition function to override the normal source parenting rule, also it's a good idea to use this in your ENT:Draw function to always make sure we're drawing in the correct position, as the hook is only called when recomputing the position.

### :large_orange_diamond: :large_blue_diamond: ENT:EmitPESound( soundname , level , pitch , volume , chan , predicted , ply , worldpos )
This basically makes ENT:EmitSound work nicely during prediction on these predicted entities, as the normal ENT:EmitSound prediction only works correctly on players and weapons due to hardcoding in the Lua binding.

By setting predicted to false this function can be used as normal, otherwise the server will not send EmitSound on the ply supplied to the function.