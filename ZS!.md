ZSGameMaker Python Wrapper

Версия: 1.0.0
Язык: Python
Назначение: удобный вызов команд ZScript через Python.


---

Как это работает

Библиотека превращает вызовы Python-функций в команды ZScript.

Например:

SizeObject(100, 200)

Выведет:

SizeObject(100, 200)

Другой пример:

SetX("Player", 50)

Выведет:

SetX(Player, 50)

---

Команды объектов

"create_object(name, file)"

Создаёт объект.

create_object("Player", "player.zs")

Результат:

create_object(Player, player.zs)

Параметры:

- "name" — имя объекта.
- "file" — файл объекта.

---

"SizeObject(w, h)"

Изменяет размер объекта.

SizeObject(100, 200)

Параметры:

- "w" — ширина.
- "h" — высота.

---

"SetImage(obj, file)"

Устанавливает изображение объекту.

SetImage("Player", "player.png")

Параметры:

- "obj" — имя объекта.
- "file" — файл изображения.

---

"SetTransparency(obj, number)"

Устанавливает прозрачность объекта.

SetTransparency("Player", 50)

Параметры:

- "obj" — имя объекта.
- "number" — значение прозрачности.

---

"SetColour(obj, number)"

Изменяет цвет объекта.

SetColour("Player", 16711680)

Параметры:

- "obj" — имя объекта.
- "number" — код цвета.

---

"Focus(obj)"

Фокусирует камеру или систему на объекте.

Focus("Player")

---

Команды позиции

"CameraPos(x, y)"

Устанавливает позицию камеры.

CameraPos(100, 200)

Параметры:

- "x" — координата по X.
- "y" — координата по Y.

---

"SetX(obj, number)"

Устанавливает координату X объекта.

SetX("Player", 100)

---

"SetY(obj, number)"

Устанавливает координату Y объекта.

SetY("Player", 200)

---

"ChangeX(obj, number)"

Изменяет координату X объекта.

ChangeX("Player", 10)

---

"ChangeY(obj, number)"

Изменяет координату Y объекта.

ChangeY("Player", -10)

---

"GoToTouchPosition(obj)"

Перемещает объект к позиции касания.

GoToTouchPosition("Player")

---

Команды движения

"MoveSteps(obj, num)"

Перемещает объект на указанное количество шагов.

MoveSteps("Player", 20)

---

"TurnLeft(obj, num)"

Поворачивает объект влево.

TurnLeft("Player", 90)

---

"PointDar(obj, num)"

Устанавливает направление объекта.

PointDar("Player", 180)

---

"Glide(obj, time, x, y)"

Плавно перемещает объект.

Glide("Player", 2, 300, 150)

Параметры:

- "obj" — имя объекта.
- "time" — время перемещения.
- "x" — конечная координата X.
- "y" — конечная координата Y.

---

Команды текста и общения

"zs_print(message)"

Выводит сообщение через команду "print".

zs_print("Hello World")

Результат:

print(Hello World)

---

"ask(text, var)"

Запрашивает значение у пользователя.

ask("Enter your name", "username")

Параметры:

- "text" — текст вопроса.
- "var" — переменная для сохранения ответа.

---

"Speak(text)"

Заставляет систему произнести текст.

Speak("Hello, player!")

---

Команды звука

"Sound(file)"

Воспроизводит звук.

Sound("jump.wav")

---

"StopSound()"

Останавливает звук.

StopSound()

---

Команды устройства

"Vibrate(time)"

Включает вибрацию.

Vibrate(500)

Параметр:

- "time" — длительность вибрации.

---

"ChangeOrientation()"

Изменяет ориентацию устройства.

ChangeOrientation()

---

"ShowSysUI()"

Показывает системный интерфейс устройства.

ShowSysUI()

---

"HideSysUI()"

Скрывает системный интерфейс устройства.

HideSysUI()

---

Команды приложений и файлов

"OpenURL(url)"

Открывает ссылку.

OpenURL("https://example.com")

---

"OpenApp(aplicationpckg)"

Открывает приложение по имени пакета.

OpenApp("com.example.app")

---

"CopyToCB(text)"

Копирует текст в буфер обмена.

CopyToCB("Hello from ZSGameMaker")

---

"ExportFile(file)"

Экспортирует файл.

ExportFile("project.zs")

---

"Execute(file)"

Запускает или выполняет файл.

Execute("script.zs")

---

Полный пример

from zsgamemaker import *

create_object("Player", "player.zs")

SizeObject(100, 100)
SetImage("Player", "player.png")

SetX("Player", 150)
SetY("Player", 250)

SetTransparency("Player", 0)
SetColour("Player", 16777215)

Speak("Hello, ZSGameMaker!")

MoveSteps("Player", 20)
TurnLeft("Player", 90)

Sound("jump.wav")
Vibrate(200)

---

Важные правила

Числа

Числа можно передавать напрямую:

SizeObject(100, 200)
SetX("Player", 50)

Строки

Текст передаётся в кавычках:

Speak("Hello")
OpenURL("https://example.com")

Имена объектов

Имя объекта обычно передаётся строкой:

SetX("Player", 100)

Пустые команды

Команды без параметров вызываются с пустыми скобками:

StopSound()
ShowSysUI()
HideSysUI()
Execute("script.zs")

---

Список всех функций

zs_print
create_object
SizeObject
ask
SetTransparency
SetColour
Focus
CameraPos
SetImage
OpenURL
OpenApp
SetX
SetY
ChangeX
ChangeY
GoToTouchPosition
MoveSteps
TurnLeft
PointDar
Glide
Vibrate
Sound
StopSound
Speak
CopyToCB
ChangeOrientation
ShowSysUI
HideSysUI
ExportFile
Execute

Автор

ZSGameMaker — Python-обёртка для удобной работы с командами ZScript.