Let's start with the most basic question, do I need this entity to be attached to the player?
In most cases, the answer is yes, you want to use this entity like a pickup.

Let's use an example from Half Life 1, a pickup like... the jump pack.

The already finished entity is [here](https://github.com/Jvs34/gmod-predictedentities/blob/master/lua/entities/sent_longjump.lua).

First off, we need to derive from the predicted entity base, like so.
Note that in my case, I always define entities in the same script file, in this case it's "sent_longjump.lua", but of course, you can use the classic method of separating the files, should you want to.

	AddCSLuaFile()

	DEFINE_BASECLASS( "base_predictedent" )

	ENT.Spawnable = true
	ENT.PrintName = "Long jump module"

Now that's done, we need to configure some of the main static variables, such as:

	ENT.AttachesToPlayer = true
	if SERVER then
		ENT.ShowPickupNotice = true
		ENT.DropOnDeath = true
	end

This will simply tell the entity base to attach the entity to the player and to show the classic item pickup notices, by emitting a pickup sound and calling the [pickup hook](http://wiki.garrysmod.com/page/GM/HUDItemPickedUp).

Also, DropOnDeath will detach the entity on the player's death.

Now, the most important step for the entity to be drawn on the player, is to define WHERE to draw it on.

	ENT.AttachmentInfo = {
		BoneName = "ValveBiped.Bip01_Spine2",
		OffsetVec = Vector( 3 , -5.6 , 0 ),
		OffsetAng = Angle( 180 , 90 , -90 ),
	}

BoneName defines the bone to attach us on, and the rest should be self-explanatory.

And as usual, for a spawnable entity ( at least in the case of sandbox ) we need to define the spawn function.

	function ENT:SpawnFunction( ply, tr, ClassName )

		if not tr.Hit then return end

		local SpawnPos = tr.HitPos + tr.HitNormal * 36

		local ent = ents.Create( ClassName )
		ent:SetSlotName( ClassName )
		ent:SetPos( SpawnPos )
		ent:SetAngles( Angle( 0 , 0 , 180 ) )
		ent:Spawn()
		return ent

	end

Note the addition of ent:SetSlotName, by default you can only carry one of the same item, but you can of course dynamically change it there.

Even though it is not ordered like this in the file, we need to define the datatable variables first.

	function ENT:SetupDataTables()
		BaseClass.SetupDataTables( self )
		self:DefineNWVar( "Bool" , "DoLongJump" )
		self:DefineNWVar( "Bool" , "LongJumping" )
		
		self:DefineNWVar( "Float" , "LongJumpSpeed" , true , "The speed to apply on a long jump" , 1 , 1000 )
		self:DefineNWVar( "Float" , "LongJumpAnimCycle" )
	end

We use an utility function from the entity base itself that handles the IDs on its own, of course keep in mind that dtvars are not infinite.
The third argument of DefineNWVar is to allow that variable to be editable or not, by default these variables are not editable ( by the user, that is ).

	function ENT:Initialize()
		BaseClass.Initialize( self )
		if SERVER then
			self:SetInButton( IN_JUMP )
			self:SetModel( "models/thrusters/jetpack.mdl" )
			self:InitPhysics()
			self:SetLongJumpSpeed( 550 )
			
			self:SetMaxHealth( 100 )
			self:SetHealth( self:GetMaxHealth() )
		end
	end


After setting the model we will need to call InitPhysics(), which is an utility function which we'll only need to call once here, as picking up and dropping an entity will properly remove the physics and initialize them when necessary.
The InButton is a special variable that is needed in some cases, if we need our entity to respond to that particular button, with self:IsKeyDown, I'll explain that in another page.

	function ENT:ResetVars()
		self:SetLongJumping( false )
		self:SetDoLongJump( false )
	end

	function ENT:Think()
		return BaseClass.Think( self )
	end

This is not needed but we need to call the baseclass' think last.

I will be skipping the animation parts of the entity.
So now we have our entity, we need to make it do something.

	function ENT:PredictedSetupMove( owner , data )
		
		if self:GetLongJumping() and owner:OnGround() then
			self:ResetVars()
		end

		if not self:GetDoLongJump() and owner:OnGround() and not owner:Crouching() and owner:KeyDown( IN_DUCK ) and self:WasKeyPressed( data ) and owner:WaterLevel() == 0 then
			if data:GetVelocity():Length2D() > owner:GetWalkSpeed() / 4 then
				owner:SetGroundEntity( NULL )
				self:SetDoLongJump( true )
			end
		end
		

		if self:GetLongJumping() then
			owner:SetGroundEntity( NULL )
		end
	end

This function corresponds to SetupMove, and in our case we use it to check if the player is crouch-jumping, and if he is, we initiate the longjump, but we won't add the velocity here just yet.

	function ENT:PredictedFinishMove( owner , data )
		if self:GetDoLongJump() then
		
			local ang = data:GetMoveAngles()
			ang.p = 0
			
			local forward = ang:Forward()
			
			self:SetLongJumping( true )
			self:EmitPESound( "HL2Player.SprintStart" , 125 , 1 , 100 , nil , true )
			owner:ViewPunch( Angle( -5 , 0 , 0 ) )
			
			local vel = forward * self:GetLongJumpSpeed() * 1.6
			
			vel.z = math.sqrt( 2 * sv_gravity:GetFloat() * ( owner:GetJumpPower() / 4 ) )
			
			data:SetVelocity(  vel )
			self:SetDoLongJump( false )
			
		end
	end
But instead here, we check if we have intiated the jump and then apply the velocity which is a (mostly) direct port of hl1's longjump code, but adapted for gmod's variables and the one defined in our entity.

	function ENT:PredictedHitGround( ply , inwater , onfloater , speed )
		self:ResetVars()
	end

Just utility code for resetting the jump variables here.

	if SERVER then
		
		function ENT:OnAttach( ply )
			self:ResetVars()
		end

		function ENT:OnDrop( ply , forced )
			self:ResetVars()
		end

		function ENT:OnInitPhysics( physobj )
			if IsValid( physobj ) then
				physobj:SetMass( 75 )
			end
			self:SetCollisionGroup( COLLISION_GROUP_NONE )
		end
	end
OnAttach and OnDrop are usually where you would want to reset SOME of the variables of the entity, in case they're tied to a singular player.

	if CLIENT then

		function ENT:Draw( flags )
			local pos , ang = self:GetCustomParentOrigin()
			if pos and ang then
				self:SetPos( pos )
				self:SetAngles( ang )
				self:SetupBones()
			end
			
			self:DrawModel( flags )
		end
		
	end

And finally, in case we need to draw some special stuff on the entity, redefine ENT:Draw().
The reason we're doing this is that it using CalcAbsolutePosition is not always reliable during draw, as the position is cached and the entity will seem to lag behind on other players.

Here's the final result:

![](https://lh3.googleusercontent.com/-RUjyDD8ZMsE/VmLforp5z4I/AAAAAAAAGVU/Ow6kmSJmSPk/s0/2015-12-05_13-59-12.png)

This is the easiest case I could think of for an example of this entity base.

Of course, being an entity base , you could do some fancy things like making the entity continuing to function on its own after being dropped, like the jetpack does.

Also, there's other entity hooks for this entity base that are not covered in this page, if you wish to know more, head over to [[Base hooks|Base-hooks]] 