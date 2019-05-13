# Группа команд для работы с текстовыми файлами для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# NewFile
- FileObject Orion.NewFile();

Создать объект файла.

***

# Open
- bool fileObject.Open('filePath', [checkExists=false]);

Попытка открытия файла (либо создания нового) по пути filePath.

(Introduced in OA 2.0.15.0) checkExists - если установлено в true - проверяет наличие файла перед открытием, возвращает false не открывая файл, если его не существует. Актуально для открытия на чтением файла, но не на запись.

Результат: true в случае успешного открытия файла.

***

# Append
- bool fileObject.Append('filePath', [checkExists=false]);

Попытка открытия файла по пути filePath на дозапись (указатель на данные ставится в конец файла).

(Introduced in OA 2.0.15.0) checkExists - если установлено в true - проверяет наличие файла перед открытием, возвращает false не открывая файл, если его не существует. Актуально для открытия на чтением файла, но не на запись.

Результат: true в случае успешного открытия файла.

***

# Opened
- bool fileObject.Opened();

Проверка валидности открытия файла.

Результат: true если файл открыт.

***

# Close
- void fileObject.Close();

Закрыть файл.

***

# ReadLine
- String fileObject.ReadLine();

Прочитать строку до переноса строки (\n).

Результат: Результат чтения данных.

***

# Read
- String fileObject.Read();

Прочитать слово (до пробела).

Результат: Результат чтения данных.

***

# WriteLine
- void fileObject.WriteLine('data');

Записать строку данных и перенос строки (\n).

***

# Write
- void fileObject.Write('data');

Записать данные.

***

# Introduced in 2.0.16.0

# Remove
- void fileObject.Remove(['filePath']);

Удалить файл по пути filePath.

Если filePath не указан - текущий файл закрывается (если он открыт) и ассистент пытается удалить его.

