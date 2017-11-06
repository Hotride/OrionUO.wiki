# Группа команд не попавшие в категории (взаимодействие с миром) для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- void Orion.SaveConfig();

Сохранить конфигурацию.

***

- void Orion.SetLight(state, [value=currentLight]);

Установить уровень освещенности.

state - Состояние включить/выключить.

value - Значение освещенности от 0 до 31.

***

- void Orion.SetWeather(state, [index=currentWeather], [effectsCount=currentCount], [temperature=currentTemperature]);

Установить погодные условия.

state - Состояние включить/выключить.

index - Порядковый номер погодного эффекта.

effectsCount - Количество эффектов на экране.

temperature - Не используется.

***

- void Orion.SetSeason(state, [index=currentIndex], [musicIndex=currentMusic]);

Установить сезон с номером.

state - Состояние включить/выключить.

index - Порядковый номер сезона.

musicIndex - Номер музыка для воспроизведения.

***

- void Orion.Track([state=false], [x=-1, y=-1]);

Скрыть/отобразить квестовую стрелку к указанным координатам. -1 в координатах определяет текущее местоположение в мире.

state - Состояние отобразить/скрыть.

x - Координата X в мире, куда указывает стрелка

y - Координата Y в мире, куда указывает стрелка

***

- bool Orion.SaveHotkeys('fileName');

Сохранить текущий набор хоткеев под названием fileName (в папку Hotkeys в корне ассиста).

Результат: true при успешном сохранении файла.

***

- bool Orion.LoadHotkeys('fileName');

Загрузить набор хоткеев c названием fileName (из папки Hotkeys в корне ассиста).

Результат: true при успешной загрузке файла.

***

- void Orion.Cast(spellIndex/'spellName', ['targetSerial']);

Произнести заклинание spellName (так же можно обращаться по порядковому номеру).

Если указан targetSerial - автоматически накладывает ставит ловушку прицела на этот объект, в ином случае - только посылает запрос каста на сервер.

***

- void Orion.UseSkill(skillIndex/'skillName', ['targetSerial']);

Использовать навык skillName (так же можно обращаться по порядковому номеру).

Если указан targetSerial - автоматически накладывает ставит ловушку прицела на этот объект, в ином случае - только посылает запрос использования навыка на сервер.

***

- int Orion.SkillValue(skillIndex/'skillName', ['type'=real]);

Получить значение навыка skillName (так же можно обращаться по порядковому номеру).

type - тип значения: real, base, cap, lock.

Результат: целочисленное значение скилла (например: 3.0 будет 30, 10.3 - 103, 50.8 - 508, 100.0 - 1000).

***

- void Orion.CloseUO();

Закрыть клиент игры.

***

- void Orion.WarMode([state=switch]);

Переключить боевой режим.

state - Включи/выключить режим войны. Если не указан - переключает текущее состояние.

***

- void Orion.Morph(['graphic'=0]);

Изменить тело персонажа на graphic.

Без параметров или 0 - возвращает тело к первоначальному состоянию.

***

- void Orion.Resend();

Синхронизация с сервером. Можно использовать раз в несколько секунд.

***

- void Orion.Sound(index);

Проиграть звук index.

***

- void Orion.EmoteAction('actionName');

Запрос воспроизведения эмоции actionName.

***

- void Orion.Print(['color'], 'text');

Вывести в системный чат

Если указан только 1 аргумент - выводится строка стандартным цветом.

color - Цвет сообщения.

text - Текст сообщения.

***

- void Orion.CharPrint('serial', 'color', 'text');

Вывести сообщение над персонажем

serial - Серийник персонажа, над которым необходимо вывести сообщение.

color - Цвет сообщения.

text - Текст сообщения.

***

- void Orion.Say('text');

Произнести в чате 'text'

***

- void Orion.BuffExists('name');

Проверка наличия баффов по имени или Graphic.

Результат: true если бафф есть.

***

- void Orion.SetFontColor(state, ['color'=0x02B2]);

Изменить цвет текста (а так же включить или выключить применение этой опции).

state - Состояние true/false.

color - Цвет текста

***

- bool Orion.GetFontColor();

Получить состояние опции замены цвета текста персонажа.

Результат: true если опция включена.

***

- String Orion.GetFontColorValue();

Получить цвет замены текста персонажа.

Результат: Цвет текста.

***

- void Orion.SetCharactersFontColor(state, ['color'=0x02B2]);

Изменить цвет текста, произносимого персонажами в мире (а так же включить или выключить применение этой опции).

state - Состояние true/false.

color - Цвет текста

***

- bool Orion.GetCharactersFontColor();

Получить состояние опции замены цвета текста персонажей мира.

Результат: true если опция включена.

***

- String Orion.GetCharactersFontColorValue();

Получить цвет замены текста персонажей мира.

Результат: Цвет текста.

***

# Introduced in 2.0.7.0

- void Orion.UseAbility('abilityName');

Использование способности abilityName.

abilityName может быть 'Primary', 'Secondary', реальное название способности (в контекстном меню редактора) или ее порядковый номер от '0' до '30'.

***

- void Orion.UseWrestlingDisarm();

Использование способности Wrestling Disarm.

***

- void Orion.UseWrestlingStun();

Использование способности Wrestling Stun.

***

# Introduced in 2.0.8.0

- void Orion.InvokeVirture('name');

...

***

# Introduced in 2.0.9.0

- void Orion.PlayWav('filePath');

Проиграть *.WAV файл по указанному пути.

***

# Introduced in 2.0.12.0

- void Orion.Screenshot();

Сделать скриншот экрана.

***

- void Orion.WaitPrompt('text', 'serial'=0, 'type'=all);

Добавить ловушку для промпта.

- text - Текст для ввода.

- serial - Серийник объекта промпта. Если 0 - проверка игнорируется.

- type - Тип промпта. all - Все типы; ascii - только ASCII промпты; unicode - только Unicode промпты.

***

- void Orion.CancelWaitPrompt();

Отменить все ловушки на промпты.

***

# Introduced in 2.0.13.0

- void Orion.LogOut();

Выйти из игры (оставив клиент включенным).

***

- MacroObject Orion.CreateClientMacro(['action'], ['subAction']);

Создать новый макрос клиента.

Результат: Объект класса MacroObject или null, если не хватило памяти.
