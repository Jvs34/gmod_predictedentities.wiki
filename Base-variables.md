This is a list of all the static variables that should be added to the entity definition before creation, and as such, should be considered "static" and never should be modified inside the entity at runtime.

### :large_orange_diamond: :large_blue_diamond: ENT.UseNWVars

**Boolean** , defaults to false

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.IsPredictedEnt

**Boolean** , defaults to true

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.AttachesToPlayer

**Boolean** , defaults to true

Allows this entity to be attached to a player, by using the offset defined in ENT.AttachmentInfo

### :large_blue_diamond: ENT.DropOnDeath

**Boolean** , defaults to true

Defines whether or not this entity should drop itself on the controlling player's death

### :large_blue_diamond: ENT.ShowPickupNotice

**Boolean** , defaults to false

Defines whether or not we should play a pickup sound and show a pickup notice on the player hud during when the entity gets picked up or dropped

### :large_blue_diamond: ENT.DontTransmitToOthers

**Boolean** , defaults to false

Makes the entity only network itself to the controlling player and whoever spectates him

### :large_orange_diamond: :large_blue_diamond: ENT.KeyAllowedKeyboard

**Number (bitflags)**

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.KeyAllowedMouse

**Number (bitflags)**

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.KeyAllowedJoystick

**Number (bitflags)**

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.KeyAllowedAll

**Number (bitflags)** , defaults to a bit sum of ENT.KeyAllowedKeyboard, ENT.KeyAllowedMouse and ENT.KeyAllowedJoystick

**This is an internal variable and you should not modify this**

### :large_orange_diamond: :large_blue_diamond: ENT.KeyAllowedFlags

**Number (bitflags)** , defaults to ENT.KeyAllowedAll

Decides what type of button the user is allowed to bind to this entity through the entity's edit menu, either keyboard, mouse or joystick, mix and match as you please

### :large_orange_diamond: :large_blue_diamond: ENT.AttachmentInfo

**Table** , defaults to nil

The table that contains the BoneName, OffsetVec and OffsetAng to show the entity on the player