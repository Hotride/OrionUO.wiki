# Класс игрового объекта для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# Serial
- String obj.Serial();

Результат: серийник объекта.

***

# Graphic
- String obj.Graphic();

Результат: тип объекта (ИД картинки).

***

# Color
- String obj.Color();

Результат: цвет объекта.

***

# X
- int obj.X();

Результат: координата X объекта в мире.

***

# Y
- int obj.Y();

Результат: координата Y объекта в мире.

***

# Z
- int obj.Z();

Результат: координата Z объекта в мире.

***

# Container
- String obj.Container();

Результат: серийник объекта-родителя. 0xFFFFFFFF если объект находится в мире.

***

# Map
- int obj.Map();

Результат: индекс карты мира объекта.

***

# Count
- int obj.Count();

Результат: количество.

***

# Flags
- int obj.Flags();

Результат: флаги объекта.

***

# Name
- String obj.Name();

Результат: имя объекта (для предметов пустое, пока не кликнут на объект).

***

# Mobile
- bool obj.Mobile();

Результат: true если объет живой.

***

# Ignored
- bool obj.Ignored();

Результат: true если объет помечен как игнорируемый.

***

# Frozen
- bool obj.Frozen();

Результат: true если объет заморожен.

***

# Poisoned
- bool obj.Poisoned();

Результат: true если объет отравлен.

***

# Flying
- bool obj.Flying();

Результат: true если объет летит (способность гаргульи).

***

# YellowHits
- bool obj.YellowHits();

Результат: true если у объета желтая полоска жизней.

***

# IgnoreCharacters
- bool obj.IgnoreCharacters();

Результат: true если объет игнорирует персонажей при перемещении.

***

# Locked
- bool obj.Locked();

Результат: true если объет нельзя сдвинуть с места и выделить (свойство предметов).

***

# WarMode
- bool obj.WarMode();

Результат: true если объет находится в режиме боя.

***

# Hidden
- bool obj.Hidden();

Результат: true если объет невидимый.

***

# IsHuman
- bool obj.IsHuman();

Результат: true если объет - человекоподобное существо.

***

# IsPlayer
- bool obj.IsPlayer();

Результат: true если объет - текущий игрок.

***

# IsCorpse
- bool obj.IsCorpse();

Результат: true если объет - труп.

***

# Layer
- int obj.Layer();

Результат: Номер слоя, в котором находится объект.

***

# IsMulti
- bool obj.IsMulti();

Результат: true если объет - мульти.

***

# EquipLayer
- int obj.EquipLayer();

Результат: Номер слоя, в котором должент находиться объект.

***

# Hits
- int obj.Hits();

Результат: Количество жизни объекта.

***

# MaxHits
- int obj.MaxHits();

Результат: Максмальное количество жизни объекта.

***

# Mana
- int obj.Mana();

Результат: Количество маны объекта.

***

# MaxMana
- int obj.MaxMana();

Результат: Максмальное количество маны объекта.

***

# Stam
- int obj.Stam();

Результат: Количество выносливости объекта.

***

# MaxStam
- int obj.MaxStam();

Результат: Максмальное количество выносливости объекта.

***

# Female
- bool obj.Female();

Результат: true если персонаж женского пола.

***

# Race
- int obj.Race();

Результат: Номер рассы объекта.

***

# Direction
- int obj.Direction();

Результат: Направление объекта.

***

# Notoriety
- int obj.Notoriety();

Результат: Злобность объекта.

***

# CanChangeName
- bool obj.CanChangeName();

Результат: true если объекту можно изменить имя.

***

# Dead
- bool obj.Dead();

Результат: true если объект мертв.

***

# Exists
- bool obj.Exists();

Результат: true если объект существует.

***

# Introduced in 2.0.8.2

# Properties
- String obj.Properties();

Результат: Получить строку свойств объекта (приходит в пакете MegaCliloc).

***

# Introduced in 2.0.12.0

# ProfileReceived
- bool obj.ProfileReceived();

Результат: true если профиль был получен от сервера.

***

# Profile
- String obj.Profile();

Результат: Содержимое профиля.

***

# Title
- String obj.Title();

Результат: Титул персонажа (отображается в папердолле).

