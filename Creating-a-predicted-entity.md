Let's start with the most basic question, do I need this entity to be attached to the player?
In most cases, the answer is yes, you want to use this entity like a pickup.

Let's use an example from Half Life 1, a pickup like... the jump pack.

First off, we need to derive from the predicted entity base, like so.
Note that in my case, I always define entities in the same script file, in this case it's "sent_longjump.lua", but of course, you can use the classic method of separating the files, should you want to.

	AddCSLuaFile()

	DEFINE_BASECLASS( "base_predictedent" )

	ENT.Spawnable = true
	ENT.PrintName = "Long jump module"
