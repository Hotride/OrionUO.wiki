# Закладка Display -> Configuration.

![display_configuration](http://www.imageup.ru/img290/2713053/tab_display_configuration.png)

1) Display data on title - Отображение информации в заголовке клиента.

- Disabled - Отключено.

- Textual - В текстовом виде.

- Colored textual - Цветная, в текстовом виде.

- Golored graphical - Цветная, с возможностью вывода картинок.

2) Double image if item stacked - Двойная картинка, если предмет может быть сложен в кучку.

3) Hight font - Увеличить шрифт для вывода информации при Colored режиме.

4) Apply notoriety color on player name - Учитывать злобность персонажа в имени при Colored режиме.

5) Text color - Цвет текста разделителей.

6) Background color - Цвет фона, если выбран 0 цвет - используется стандартный цвет окна, принятый в системе. Для черного цвета используйте цвет 000001.

7) Insert command - Вставить комманду из списка.

8) Set title from group - Заменить сожержимое "Title data" на шаблок, занесенный в выбранную группу.

9) Title data - Контент для отображения в заголовке.

Элементы заголовка могут быть изменены непосредственно в тексте, используя атрибуты:

"text", "id", "hue", "mincolor", "midcolor", "color", "background", "bgmincolor", "bgmidcolor", "bgcolor", "minval", "midval", "%"

Например:

Armor: {ar id=0x0123} Выведет в заголовок (при включенном Colored graphical) "Armor: <картинка><значение>".