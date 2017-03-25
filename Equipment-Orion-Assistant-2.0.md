#A group of commands to work with clothes and dress/undress.

List of layers:

- RightHand

- LeftHand

- Shoes

- Pants

- Shirt

- Helmet

- Gloves

- Ring

- Talisman

- Necklace

- Hair

- Waist

- InnerTorso

- Bracelet

- Face

- Beard

- MidTorso

- Earrings

- Arms

- Cloak

- Backpack

- Robe

- Eggs

- Legs

- Mount

- Buy

- Resale

- Sell

- Bank

***

Command format:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.SetDressBag(['serial'=targetRequest]);

Change the serial of bag for clothes on "serial".

Request target to be aimed at the desired object, if parameters were not specified.

***

- void Orion.UnsetDressBag();

Reset the serial of bag.

***

- void Orion.SetArm ('setName');

Set the weapon/shield.

***

- void Orion.UnsetArm ('setName');

Clear setName.

***

- void Orion.SetDress ('setName');

Set the clothes in the 'setName' (except weapons and shields).

***

- void Orion.UnsetDress ('setName');

Clear setName.

***

- void Orion.Arm('setName');

Dress setName.

Before dressing, if the option of safe dressing is turned on, removes all clothes in layers 1/2 (left and right hand) and then the rest.

***

- void Orion.Disarm();

Disarm your weapon/shield.

***

- void Orion.Dress('setName');

Dress setName.

Before dressing, if the option of safe dressing is turned on, removes all clothes in layers 1/2 (left and right hand) and then the rest.

***

- void Orion.Undress();

Take off all but the weapons and shields.

***

- void Orion.Unequip ('layerName');

Remove the object from the specified layer.

***

- void Orion.Equip ('serial');

Dress the specified item.

***

- void Orion.EquipT('graphic', ['color'=0xFFFF]);

Find the item in the character backpack/sub-packs and bags with the type "graphic" and "color" (if required) and dress them.