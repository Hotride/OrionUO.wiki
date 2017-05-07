# Группа команд для работы с текстовыми файлами для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

- FileObject Orion.NewFile();

Создать объект файла.

***

- bool fileObject.Open('filePath');

Попытка открытия файла (либо создания нового) по пути filePath.

Результат: true в случае успешного открытия файла.

***

- bool fileObject.Append('filePath');

Попытка открытия файла по пути filePath на дозапись (указатель на данные ставится в конец файла).

Результат: true в случае успешного открытия файла.

***

- bool fileObject.Opened();

Проверка валидности открытия файла.

Результат: true если файл открыт.

***

- void fileObject.Close();

Закрыть файл.

***

- String fileObject.ReadLine();

Прочитать строку до переноса строки (\n).

Результат: Результат чтения данных.

***

- String fileObject.Read();

Прочитать слово (до пробела).

Результат: Результат чтения данных.

***

- void fileObject.WriteLine('data');

Записать строку данных и перенос строки (\n).

***

- void fileObject.Write('data');

Записать данные.
