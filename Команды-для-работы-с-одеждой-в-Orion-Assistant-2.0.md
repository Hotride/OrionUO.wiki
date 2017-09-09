# Группа команд для работы с одеждой и переодеванием для Orion Assistant 2.0.

Список слоев:

1 - RightHand

2 - LeftHand

3 - Shoes

4 - Pants

5 - Shirt

6 - Helmet

7 - Gloves

8 - Ring

9 - Talisman

10 - Necklace

11 - Hair

12 - Waist

13 - InnerTorso

14 - Bracelet

15 - Face

16 - Beard

17 - MidTorso

18 - Earrings

19 - Arms

20 - Cloak

21 - Backpack

22 - Robe

23 - Eggs

24 - Legs

25 - Mount

26 - Buy

27 - Resale

28 - Sell

29 - Bank

***

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.SetDressBag(['serial'=targetRequest]);

Изменить серийник сумки для одежды на serial.

Без параметров вызывает прицел для наведения на желаемый объект.

***

- void Orion.UnsetDressBag();

Сбросить серийник сумки для одежды.

***

- void Orion.SetArm('setName');

Запомнить оружее.

***

- void Orion.UnsetArm('setName');

Очистить набор setName.

***

- void Orion.SetDress('setName');

Запомнить одежду в набор setName (кроме оружия и щита).

***

- void Orion.UnsetDress('setName');

Очистить набор setName.

***

- void Orion.Arm('setName');

Одеть набор setName.

Перед началом одевания, если включена опция безопасного переодевания - снимает с себя все находящееся в слоях 1/2 (левая и правая рука) и после этого одевает.

***

- void Orion.Disarm();

Разоружиться.

***

- void Orion.Dress('setName');

Одеть набор setName.

Перед началом одевания, если включена опция безопасного переодевания - снимает с себя все находящееся в слоях 1/2 (левая и правая рука) и после этого одевает.

***

- void Orion.Undress();

Снять с себя все кроме оружия и щита.

***

- void Orion.Unequip('layerName');

Снять предмет с указанного слоя.

***

- void Orion.Equip('serial');

Одеть указанный предмет.

***

- void Orion.EquipT('graphic', ['color'=0xFFFF]);

Найти предмет в рюкзаке и подсумках персонажа с типом graphic и цветом color (при необходимости) и одеть.
