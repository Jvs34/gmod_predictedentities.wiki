Now that we finally defined the entity, how do we give it to the player? It's pretty simple.

	local mypredent = ents.Create( "sent_longjump" )
	if IsValid( mypredent ) then
		mypredent:SetSlotName( "myslotname" )
		mypredent:SetPos( ply:GetPos() )
		mypredent:Spawn()
		if not mypredent:Attach( ply , true ) then
			mypredent:Remove()
		end
	end

We can create it like a normal entity, but before calling :Spawn() we need to define the slot name that it will use.
This of course can depend on your gamemode, if you only want one slot to be occupied by "power ups".

After that, we need to make the player equip it, by calling :Attach( theplayer ) and true as the second argument to force the pickup.

If the second argument isn't filled in, the :Attach will follow the gamemode rules, such as [obeying PlayerCanPickupItem](http://wiki.garrysmod.com/page/GM/PlayerCanPickupItem) or even the entity itself.

Of course, even with forced attach enabled the entity won't override the current slot if it's already in use.

And as you can see from the example, if :Attach doesn't work for whatever reason, it is a good idea to remove the entity rather than it standing around.