Let's start with the most basic question, do I need this entity to be attached to the player?
In most cases, the answer is yes, you want to use this entity like a pickup.

Let's use an example from Half Life 1, a pickup like... the jump pack.

First off, we need to derive from the predicted entity base, like so.

	AddCSLuaFile()

	DEFINE_BASECLASS( "base_predictedent" )

	ENT.Spawnable = true
	ENT.PrintName = "Long jump module"
