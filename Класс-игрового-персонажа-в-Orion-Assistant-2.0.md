# Класс игрового персонажа для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# Serial
- String Player.Serial();

Результат: серийник объекта.

***

# Graphic
- String Player.Graphic();

Результат: тип объекта (ИД картинки).

***

# Color
- String Player.Color();

Результат: цвет объекта.

***

# X
- int Player.X();

Результат: координата X объекта в мире.

***

# Y
- int Player.Y();

Результат: координата Y объекта в мире.

***

# Z
- int Player.Z();

Результат: координата Z объекта в мире.

***

# Container
- String Player.Container();

Результат: серийник объекта-родителя. 0xFFFFFFFF если объект находится в мире.

***

# Map
- int Player.Map();

Результат: индекс карты мира объекта.

***

# Count
- int Player.Count();

Результат: количество.

***

# Flags
- int Player.Flags();

Результат: флаги объекта.

***

# Name
- String Player.Name();

Результат: имя объекта (для предметов пустое, пока не кликнут на объект).

***

# Mobile
- bool Player.Mobile();

Результат: true если объет живой.

***

# Ignored
- bool Player.Ignored();

Результат: true если объет помечен как игнорируемый.

***

# Frozen
- bool Player.Frozen();

Результат: true если объет заморожен.

***

# Poisoned
- bool Player.Poisoned();

Результат: true если объет отравлен.

***

# Paralyzed
- bool Player.Paralyzed();

Результат: true если объет парализован.

***

# Flying
- bool Player.Flying();

Результат: true если объет летит (способность гаргульи).

***

# YellowHits
- bool Player.YellowHits();

Результат: true если у объета желтая полоска жизней.

***

# IgnoreCharacters
- bool Player.IgnoreCharacters();

Результат: true если объет игнорирует персонажей при перемещении.

***

# Locked
- bool Player.Locked();

Результат: true если объет нельзя сдвинуть с места и выделить (свойство предметов).

***

# WarMode
- bool Player.WarMode();

Результат: true если объет находится в режиме боя.

***

# Hidden
- bool Player.Hidden();

Результат: true если объет невидимый.

***

# IsHuman
- bool Player.IsHuman();

Результат: true если объет - человекоподобное существо.

***

# IsPlayer
- bool Player.IsPlayer();

Результат: true если объет - текущий игрок.

***

# IsCorpse
- bool Player.IsCorpse();

Результат: true если объет - труп.

***

# Layer
- int Player.Layer();

Результат: Номер слоя, в котором находится объект.

***

# IsMulti
- bool Player.IsMulti();

Результат: true если объет - мульти.

***

# EquipLayer
- int Player.EquipLayer();

Результат: Номер слоя, в котором должент находиться объект.

***

# Hits
- int Player.Hits();

Результат: Количество жизни объекта.

***

# MaxHits
- int Player.MaxHits();

Результат: Максмальное количество жизни объекта.

***

# Mana
- int Player.Mana();

Результат: Количество маны объекта.

***

# MaxMana
- int Player.MaxMana();

Результат: Максмальное количество маны объекта.

***

# Stam
- int Player.Stam();

Результат: Количество выносливости объекта.

***

# MaxStam
- int Player.MaxStam();

Результат: Максмальное количество выносливости объекта.

***

# Female
- bool Player.Female();

Результат: true если персонаж женского пола.

***

# Race
- int Player.Race();

Результат: Номер рассы объекта.

***

# Direction
- int Player.Direction();

Результат: Направление объекта.

***

# Notoriety
- int Player.Notoriety();

Результат: Злобность объекта.

***

# CanChangeName
- bool Player.CanChangeName();

Результат: true если объекту можно изменить имя.

***

# Dead
- bool Player.Dead();

Результат: true если объект мертв.

***

# Str
- int Player.Str();

Результат: Значение характеристики сила объекта.

***

# Int
- int Player.Int();

Результат: Значение характеристики интеллект объекта.

***

# Dex
- int Player.Dex();

Результат: Значение характеристики ловкость объекта.

***

# LockStrState
- int Player.LockStrState();

Результат: Значение перспективы роста характеристики сила объекта.

***

# LockIntState
- int Player.LockIntState();

Результат: Значение перспективы роста характеристики интеллект объекта.

***

# LockDexState
- int Player.LockDexState();

Результат: Значение перспективы роста характеристики ловкость объекта.

***

# Weight
- int Player.Weight();

Результат: Значение характеристики вес объекта.

***

# MaxWeight
- int Player.MaxWeight();

Результат: Значение характеристики максимальный вес объекта.

***

# Armor
- int Player.Armor();

Результат: Значение характеристики защита объекта.

***

# Gold
- int Player.Gold();

Результат: Значение характеристики золото объекта.

***

# StatsCap
- int Player.StatsCap();

Результат: Значение характеристики максимальная сумма характеристик (сила+интеллект+ловкость) объекта.

***

# Followers
- int Player.Followers();

Результат: Количество подчиненных объекту существ.

***

# MaxFollowers
- int Player.MaxFollowers();

Результат: Максимально доступное количество подчиненных объекту существ.

***

# FireResistance
- int Player.FireResistance();

Результат: Значение защиты от огня объекта.

***

# ColdResistance
- int Player.ColdResistance();

Результат: Значение защиты от холода объекта.

***

# PoisonResistance
- int Player.PoisonResistance();

Результат: Значение защиты от яда объекта.

***

# EnergyResistance
- int Player.EnergyResistance();

Результат: Значение защиты от енергии объекта.

***

# Luck
- int Player.Luck();

Результат: Значение характеристики удача объекта.

***

# MinDamage
- int Player.MinDamage();

Результат: Значение минимального урона объекта.

***

# MaxDamage
- int Player.MaxDamage();

Результат: Значение максимального урона объекта.

***

# TithingPoints
- int Player.TithingPoints();

Результат: Количество очков навыков объекта.

***

# StealthSteps
- int Player.StealthSteps();

Результат: Количество шагов, сделанных объектом в состоянии невидимости.

***

# Introduced in 2.0.10.0

# Properties
- String Player.Properties();

Результат: Получить строку свойств объекта (приходит в пакете MegaCliloc).

***

# Introduced in 2.0.12.0

# ProfileReceived
- bool Player.ProfileReceived();

Результат: true если профиль был получен от сервера.

***

# Profile
- String Player.Profile();

Результат: Содержимое профиля.

***

# Title
- String Player.Title();

Результат: Титул персонажа (отображается в папердолле).

***

# Introduced in 3.0.0.0

# BankSerial
- String Player.BankSerial();

Получить серийник банка, если он был открыть для текущей сессии.

Результат: Серийник банка или 0x00000000, если банк не был открыт для текущей сессии.

