#Команды для Orion Assist.

Формат команд:

**name** _**requiredParameters**_ [_optionalParameters=defaultValue_]

***

- Info [serial=targetRequest]

Вывод информации о объекте serial в текстовое окно. Без параметров вызывает прицел для наведения на желаемый объект.

***

- InfoTile ['lasttile'=targetRequest]

Вывод информации о 'lasttile' (тайл, на который был наведен прицел в клиенте в последний раз) в текстовое окно. Без параметров вызывает прицел для наведения на желаемый тайл.

***

- SaveConfig

Сохранить конфигурацию.

***

- SetDressBag [serial=targetRequest]

Изменить серийник сумки для одежды на serial. Без параметров вызывает прицел для наведения на желаемый объект.

***

- UnsetDressBag

Сбросить серийник сумки для одежды.

***

- GetStatus [serial=self]

Запрос статуса объекта serial.

***

- Click [serial=self]

Запрос клика на объект serial.

***

- UseObject [serial=self]

Запрос использования (даблклик) объекта serial.

***

- Attack [serial=self]

Запрос атаки объекта serial.

***

- UseType graphic [color=0xFFFF] [container=self] [recurse=true]

Поиск объекта по типу graphic и цвету color (при необходимости) в контейнере container. recurse - осуществит поиск в подконтейнерах.

***

- UseFromGround graphic [color=0xFFFF] [distance=useObjectsDistance]

Поиск объекта по типу graphic и цвету color (при необходимости) на земле в пределах дистанции distance.

***

- TextOpen

Открыть текстовое окно.

***

- TextClose

Закрыть текстовое окно.

***

- TextClear

Очистить текстовое окно.

***

- TextPrint 'text'

Напечатать text в текстовое окно.

***

- Print color 'text'

Вывести в системный чат сообщение text цветом color.

***

- Wait delay

Ждать delay миллисекунд до перехода на следующую инструкцию.

***

- Return

Завершить выполнение макроса.

***

- Repeat

Начать выполнение макроса с самого начала.

***

- Terminate scriptName

Завершить выполнение всех макросов с названием scriptName (регистр не важен).

***

- IfSkill skillIndex/skillName operator value

Проверить значение навыка skillName (так же можно обращаться по порядковому номеру) одним из предоставленных операторов сравнения со значением value (как целочисленными значениями: 1010 соответствует 101.0 навыка; так и с плавающей точкой: 101.0 соответствует 101.0).

***

- EndIf

Окончание блока If*

***

- WaitTargetType graphic [color=0xFFFF] [container=self] [delay=WaitTargetsDelay]

Поиск объекта с типом graphic и цветом color (при необходимости) в контейнере container и навести на него прицел, задержка на появление прицела delay.

***

- WaitTargetGround graphic [color=0xFFFF] [distance=searchObjectsDistance] [delay=WaitTargetsDelay]

Поиск объекта с типом graphic и цветом color (при необходимости) на земле и навести на него прицел, задержка на появление прицела delay.

***

- WaitTargetObject serial [delay=WaitTargetsDelay]

Навести таргет на объект serial, задержка на появление прицела delay.

***

- WaitTargetLast [delay=WaitTargetsDelay]

Навести таргет на последнюю цель, задержка на появление прицела delay.

***

- WaitTargetSelf [delay=WaitTargetsDelay]

Навести таргет на себя, задержка на появление прицела delay.

***

- WaitTargetTile 'lasttile'/{graphic x y z} [delay=WaitTargetsDelay]

Навести таргет на землю в x, y, z, задержка на появление прицела delay.

***

- WaitTargetTileRelative x y z [serial=self] [delay=WaitTargetsDelay]

Навести таргет на землю с со смещением относительно объекта serial на x, y, z, задержка на появление прицела delay.

***

- CancelTarget

Отмена текущего прицела в клиенте.

***

- SetLight on/off [value=currentLight]

Установить уровень освещенности value (максимум 32).

***

- SetWeather on/off [index=currentWeather] [effectsCount=currentCount] [temperature=currentTemperature]

Установить погодные условия с номером index, количеством эффектов на экране effectsCount, температура не работает.

***

- SetSeason on/off [index=currentIndex] [musicIndex=currentMusic]

Установить сезон с номером index и проигрываемой музыкой musicIndex.

***

- Cast spellIndex/spellName

Произнести заклинание spellName (так же можно обращаться по порядковому номеру).

***

- UseSkill skillIndex/skillName

Использовать навык skillName (так же можно обращаться по порядковому номеру).

***

- HelpGump

Запрос меню помощи сервера.

***

- CloseUO

Закрыть клиент игры.

***

- WarMode [on/off=switch]

Переключить боевой режим.

***

- Morph [graphic=off]

Изменить тело персонажа на graphic. Без параметров или 0 - возвращает тело к первоначальному состоянию.

***

- Resend

Синхронизация с сервером.

***

- Say 'some text'

Произнести в чате 'some text'

***

- CharPrint serial color 'some text'

Вывести сообщение 'some text' над персонажем serial цветом color.

***

- RenameMount serial 'new name'

Переименовать принадлежащее вам животное serial.

***

- PlaySound index"

Проиграть звук index.

***

- EmoteAction actionName

Запрос воспроизведения эмоции actionName.

***

- Hide [serial=target]

Спрятать объект serial. Без параметров вызывает прицел для указания объекта.

***

- BlockMoving blockmoving on/off

Заблокировать возможность перемещения персонажа.

***

- Drop serial count x y z

Бросить предмет serial количеством count в координаты x, y, z в мире.

***

- DropHere [serial=target] [count=all]

Сбросить предмет serial под ноги количеством count. Без параметров вызывает прицел для указания желаемого объекта.

***

- MoveItem serial [count=all] [container=backpack] [x y] [z]

Переместить объект serial количеством count в контейнер container по координатам x, y, z (z при броске на землю).

***

- SetArm setName

Запомнить оружее.

***

- UnsetArm setName

Очистить набор setName.

***

- Arm setName

Одеть набор setName.

***

- Disarm disarm

Разоружиться.

***

- SetDress setName

Запомнить одежду в набор setName (кроме оружия и щита).

***

- UnsetDress setName

Очистить набор setName.

***

- Dress setName

Одеть набор setName.

***

- Undress

Снять с себя все кроме оружия и щита.

***

- Equip serial

Одеть указанный предмет.

***

- Unequip layer

Снять предмет с указанного слоя.

***

- EquipT graphic [color=0xFFFF]

Найти предмет в рюкзаке и подсумках персонажа с типом graphic и цветом color (при необходимости) и одеть.

***

- SaveHotkeys fileName

Сохранить текущий набор хоткеев под названием fileName (в папку Hotkeys в корне ассиста).

***

- LoadHotkeys fileName

Загрузить набор хоткеев c названием fileName (из папки Hotkeys в корне ассиста).

***

- Track [on=off] [x=-1 y=-1]

Скрыть/отобразить квестовую стрелку к указанным координатам. -1 в координатах определяет текущее местоположение в мире.

***

- WaitMenu prompt choice [delay]

Ожидание меню с заголовком prompt для выбора в нем объекта choice, ограниченное по времени delay (мс).

***

- InfoMenu

Вывести в журнал информацию о контенте последнего пришдшего меню от сервера.

***

- ShowJournal [linesCount=maxLines]

Вывести содержимое журнала в текстовое окно, linesCount - количество выводимых строк.

***

- ClearJournal ['pattern'] [serial=0xFFFFFFFF] [color=0xFFFF] [type=all]

Очистка журнала, без параметров - очищает весь журнал ассиста, в ином случае - работает аналогично IfJournal, только с удалением.

***

- JournalIgnoreCase [on=off]

Включить/выключить игнорирование регистра для поиска текста в журнале.

***

- IfJournal 'pattern' [serial=0] [color=0xFFFF] [type=all]

Поиск текста 'pattern' в журнале (может быть несколько шаблонов, разделенных |) от объекта serial цветом color типом type.

Type может быть: all (все сообщения), my/self (только свои сообщения), sys/system (только системные сообщения). Параметр type может складываться, например 'sys|my' - будет искать только системные сообщения или сообщения вашего персонажа.

При serial = 0 этот параметр не учитывается.

***

- WaitJournal 'pattern' [waitDelay=10000] [serial=0] [color=0xFFFF] [type=all]

Ожидание текста 'pattern' в журнале (может быть несколько шаблонов, разделенных |) (с предварительным сканированием существующих записей), ограниченное временем waitDelay (мс) от объекта serial цветом color типом type.

Type может быть: all (все сообщения), my/self (только свои сообщения), sys/system (только системные сообщения). Параметр type может складываться, например 'sys|my' - будет искать только системные сообщения или сообщения вашего персонажа.

При serial = 0 этот параметр не учитывается.

Например: WaitJournal 'You put|You fail|too far' 15000 0 -1 sys

***

- IfObj serial {property operator value/prop}

Сравнение информации о свойствах и характеристиках объекта.

Для булевых типов может отсутствовать оператор и value/prop. Так же, возможна проверка отрицательных значений для булевых типов, например: !dead.

Количество данных для сравнения может быть неограниченное количество, например:

IfObj self !hidden !dead hits < 77 mana >= 20 poisoned

...

EndIf

***

- Mining action [params]

Управление внутренним скриптом для обкопки. Возможные варианты действий:

Mining start minX maxX minY maxY cycleType - задать прямоугольник для обкопки. cycleType: once - пройти по тайлам 1 раз и прерваться, forever - бесконечный проход по тайлам.

Mining dig [delay] - начать копать текущий тайл, delay - задержка на появление таргета.

Mining next - сместиться на следующий тайл.

***

- FindType graphic [color=0xFFFF] [container=self] [distance=searchObjectsDistance] [recurse=true]

Поиск объекта по типу graphic и цвету color (если требуется) в контейнере container на расстоянии distance (для поиска на земле), при recurse используется поиск в подконтейнерах.

***

- Ignore serial [on/off=on]

Установить/снять флаг игнорирования на объект.

***

- IgnoreReset

Снять флаг игнорирования со всех объектов.

***

- CancelMenu prompt [delay]

Отмена последнего меню (если оно было и не было реакции на него) с заголовком prompt, ограниченное по времени delay (мс).