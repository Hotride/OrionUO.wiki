# Группа команд для работы с текстовым окном для Orion Assistant 2.0.

**TextWindow является статическим классом как и класс Orion, тоесть ссылка на него всегда присутствует.**

Формат команд:

**ReturnType** **NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

- ReturnType - возвращаемое значение функции (void - функция ничего не возвращает);

- NameSpace - область видимости функции;

- name - имя функции;

- requiredParameters - обязательные параметры;

- optionalParameters - не обязательные параметры, значение по умолчанию указано после знака =

***
# void TextWindow.Open();

Открыть текстовое окно.

***

# void TextWindow.Close();

Закрыть текстовое окно.

***

# void TextWindow.Clear();

Очистить текстовое окно.

***

# void TextWindow.Print('text');

Напечатать text в текстовое окно.

***

# Introduced in 2.0.13.0

# void TextWindow.SetPos(x, y);

Переместить текстовое окно (если оно открыто) в указанные координаты.

***

# void TextWindow.SetSize(width, height);

Установить текстовому окну (если оно открыто) указанный размер.

***

# Introduced in 2.0.16.0

# void TextWindow.SaveToFile('filePath');

Сохранить содержимое текстового окна в файл по пути filePath.
