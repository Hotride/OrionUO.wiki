# Группа команд для работы с текстовым окном для Orion Assistant 2.0.

**TextWindow является статическим классом как и класс Orion, тоесть ссылка на него всегда присутствует.**

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);


***
# Open
- void TextWindow.Open();

Открыть текстовое окно.

***

# Close
- void TextWindow.Close();

Закрыть текстовое окно.

***

# Clear
- void TextWindow.Clear();

Очистить текстовое окно.

***

# Print
- void TextWindow.Print('text');

Напечатать text в текстовое окно.

***

# Introduced in 2.0.13.0

# SetPos
- void TextWindow.SetPos(x, y);

Переместить текстовое окно (если оно открыто) в указанные координаты.

***

# SetSize
- void TextWindow.SetSize(width, height);

Установить текстовому окну (если оно открыто) указанный размер.

***

# Introduced in 2.0.16.0

# SaveToFile
- void TextWindow.SaveToFile('filePath');

Сохранить содержимое текстового окна в файл по пути filePath.

