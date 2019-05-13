# Класс сообщения журнала для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# Serial
- String msg.Serial();

Результат: серийник объекта, к которому привязано сообщение.

***

# Timer
- int msg.Timer();

Результат: временная метка сообщения.

***

# Color
- String msg.Color();

Результат: цвет сообщения.

***

# Text
- String msg.Text();

Результат: текст сообщения.

***

# Flags
- int msg.Flags();

Результат: флаги сообщения.

***

# FindTextID
- int msg.FindTextID();

Результат: индекс текста в поисковом запросе от 0 до количества наборов в запросе.

***

# Introduced in 2.0.8.0

# SetText
- void msg.SetText('newText');

Изменить текст строки журнала на newText.

