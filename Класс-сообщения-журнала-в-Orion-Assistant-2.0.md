# Класс сообщения журнала для Orion Assistant 2.0.

Формат команд:

**NameSpace**.**name**(_**requiredParameters**_, [_optionalParameters=defaultValue_]);

***

# String msg.Serial();

Результат: серийник объекта, к которому привязано сообщение.

***

# int msg.Timer();

Результат: временная метка сообщения.

***

# String msg.Color();

Результат: цвет сообщения.

***

# String msg.Text();

Результат: текст сообщения.

***

# int msg.Flags();

Результат: флаги сообщения.

***

# int msg.FindTextID();

Результат: индекс текста в поисковом запросе от 0 до количества наборов в запросе.

***

# Introduced in 2.0.8.0

# void msg.SetText('newText');

Изменить текст строки журнала на newText.

