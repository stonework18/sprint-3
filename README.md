# sprint-3
# ООП и другие полезные вещи, которые нужно знать

**ФИО:** Горбунов Артём

**Группа:** ПИЖ-б-о-25-1

## Пройденные и изученные темы
Были пройдены темы курса:
1. Объекты и классы
2. Знакомство с ООП
3. Python: новый уровень
4. Расширенные возможности Python
5. Финальный проект спринта: «Изгиб Питона»

<img width="801" height="487" alt="{CF7C4075-7DCA-4712-8A33-C96D1BD0C567}" src="https://github.com/user-attachments/assets/af599306-139a-4f6b-88bb-d3d09d84dc13" />

Я изучил классы, объекты, атрибуты класса, методы, наследование, полиморфизм, инкапсуляцию, итераторы и генераторы, лямбда-функции, декораторы. 

## Теория

Класс - это шаблон (чертёж) для создания объектов. Описывает, какие у объектов будут данные и что они умеют делать. Имя класса стоит писать с большой буквы, без разделителей.

```
class DogHouse:  # класс DogHouse — шаблон
    pass
```

---

Объект класса - это конкретная вещь, созданная по шаблону. У каждого объекта свои данные.

```python
dog1 = Dog()   # объект (экземпляр) класса Dog
dog2 = Dog()   # ещё один, независимый объект
```
dog1 и dog2 — разные объекты одного класса. 

---

Атрибуты - это данные, хранящиеся в классе или объекте. Бывают двух видов.

Атрибуты экземпляра — свои у каждого объекта (обычно задаются в __init__):

```python
class Dog:
    def __init__(self, name, age):   # self — ссылка на конкретный объект
        self.name = name  # атрибут экземпляра
        self.age = age

dog1 = Dog("Шарик", 3)
dog2 = Dog("Бобик", 5)
print(dog1.name)   # Шарик
print(dog2.name)   # Бобик — у каждого своё
```
Атрибуты класса — общие для всех объектов, задаются прямо в теле класса:

```python
class Dog:
    species = "Canis familiaris"    # атрибут класса — одинаков у всех

dog1 = Dog()
dog2 = Dog()
print(dog1.species)   # Canis familiaris
print(dog2.species)   # Canis familiaris
```
Изменять атрибут класса через объект (dog1.species = ...) — плохая практика, это создаст атрибут экземпляра, а не изменит общий.

---

Методы класса - это функции внутри класса — действия, которые умеют выполнять объекты.

```python
class Dog:
    def __init__(self, name):
        self.name = name

    def bark(self):                 # метод экземпляра
        return f"{self.name}: Гав!"

dog = Dog("Шарик")
print(dog.bark())                   # Шарик: Гав!
```
Первый параметр метода — всегда self (ссылка на сам объект). Через self метод обращается к данным объекта.

Особые виды методов:

```python
class Dog:
    species = "Canis familiaris"

    def __init__(self, name):  # конструктор — вызывается при создании
        self.name = name

    def bark(self):  # обычный метод экземпляра
        return f"{self.name}: Гав!"

    @classmethod
    def get_species(cls):  # метод класса — работает с классом, а не с объектом
        return cls.species

    @staticmethod
    def is_mammal():  # статический метод — не зависит ни от класса, ни от объекта
        return True
```
@classmethod — получает cls (сам класс), полезен для альтернативных конструкторов.

@staticmethod — просто функция «внутри класса», без доступа к self/cls.

---

Наследование - это создание нового класса на основе существующего, чтобы переиспользовать код и расширять его.

```python
class Animal:                       # родительский класс (базовый)
    def __init__(self, name):
        self.name = name

    def speak(self):
        return "..."

class Cat(Animal):                  # дочерний класс наследует Animal
    def speak(self):                # переопределяем метод
        return f"{self.name}: Мяу!"

class Dog(Animal):
    def speak(self):
        return f"{self.name}: Гав!"

cat = Cat("Мурка")
dog = Dog("Шарик")
print(cat.speak())   # Мурка: Мяу!
print(dog.speak())   # Шарик: Гав!
```
Дочерний класс получает все атрибуты и методы родителя и может:
- добавлять свои;
- переопределять (заменять) существующие;
- вызывать родительские через super().

```python
class Cat(Animal):
    def __init__(self, name, color):
        super().__init__(name)      # вызываем конструктор родителя
        self.color = color
```

---

Полиморфизм - это способность разных классов по-разному вести себя при вызове одного и того же метода. «Один интерфейс — разная реализация».

```python
animals = [Cat("Мурка"), Dog("Шарик")]

for animal in animals:
    print(animal.speak())    # у каждого свой результат
# Мурка: Мяу!
# Шарик: Гав!
```
Мы вызываем один и тот же метод speak(), но каждый класс выполняет его по-своему. Коду не важно, кто именно перед ним — он просто вызывает speak().

Ещё пример — встроенный полиморфизм:

```python
print(len("привет"))     # 6   — len работает со строкой
print(len([1, 2, 3]))    # 3   — и со списком
```
Один и тот же len() по-разному работает с разными типами — это тоже полиморфизм.

## Финальный проект спринта
В конце ожидалось выполнить финальный проект спринта: "Изгиб Питона".

Требовалось:
- Получить и развернуть заготовку проекта на своём компьютере.
- Выполнить задание, протестировать свою программу локально.

Задание:
- Напишите классы GameObject, Apple и Snake, а также их атрибуты и методы.
- Допишите основной цикл игры в функции main().
- Всё, к чему можно написать докстринги, должно содержать докстринги.
- Код должен соответствовать PEP 8.

---

Для начала я клонировал репозиторий и создал и активировал виртуальное окружение.

<img width="538" height="165" alt="image" src="https://github.com/user-attachments/assets/5ca77730-0ef2-442e-bfad-08940236e803" />

<img width="367" height="105" alt="{36804686-7017-4076-B705-7933A429D3F1}" src="https://github.com/user-attachments/assets/a985f660-0e57-455a-a69d-20c978d91a46" />

---

Дальше я работал в файле `the_snake.py`

<img width="314" height="200" alt="{F727F14A-4585-4619-A8C0-8AE696403F2D}" src="https://github.com/user-attachments/assets/51b8049b-3159-4646-ae4f-6e5b9c32d9e5" />

Написал классы и их атрибуты и методы.
```
class GameObject:
    """Базовый класс для игровых объектов."""

    def __init__(self):
        """Инициализирует базовые атрибуты объекта."""
        self.position = (SCREEN_WIDTH // 2, SCREEN_HEIGHT // 2)
        self.body_color = None

    def draw(self):
        """Абстрактный метод для отрисовки объекта."""
        pass


class Apple(GameObject):
    """Класс яблока, наследуется от GameObject."""

    def __init__(self):
        """Инициализирует яблоко и задаёт его начальную позицию."""
        super().__init__()
        self.body_color = APPLE_COLOR
        self.randomize_position()

    def randomize_position(self):
        """Устанавливает случайное положение яблока на игровом поле."""
        self.position = (
            randint(0, GRID_WIDTH - 1) * GRID_SIZE,
            randint(0, GRID_HEIGHT - 1) * GRID_SIZE,
        )

    def draw(self):
        """Отрисовывает яблоко на игровой поверхности."""
        rect = pygame.Rect(self.position, (GRID_SIZE, GRID_SIZE))
        pygame.draw.rect(screen, self.body_color, rect)
        pygame.draw.rect(screen, BORDER_COLOR, rect, 1)


class Snake(GameObject):
    """Класс змейки, наследуется от GameObject."""

    def __init__(self):
        """Инициализирует начальное состояние змейки."""
        super().__init__()
        self.length = 1
        self.positions = [self.position]
        self.direction = RIGHT
        self.next_direction = None
        self.body_color = SNAKE_COLOR
        self.last = None

    def update_direction(self):
        """Обновляет направление движения змейки."""
        if self.next_direction:
            self.direction = self.next_direction
            self.next_direction = None

    def move(self):
        """Обновляет позицию змейки."""
        head_x, head_y = self.get_head_position()
        dx, dy = self.direction
        new_head = (
            (head_x + dx * GRID_SIZE) % SCREEN_WIDTH,
            (head_y + dy * GRID_SIZE) % SCREEN_HEIGHT,
        )
        self.positions.insert(0, new_head)

        if len(self.positions) > self.length:
            self.last = self.positions.pop()
        else:
            self.last = None

    def draw(self):
        """Отрисовывает змейку на экране, затирая след."""
        for position in self.positions[:-1]:
            rect = pygame.Rect(position, (GRID_SIZE, GRID_SIZE))
            pygame.draw.rect(screen, self.body_color, rect)
            pygame.draw.rect(screen, BORDER_COLOR, rect, 1)

        # Отрисовка головы змейки:
        head_rect = pygame.Rect(self.positions[0], (GRID_SIZE, GRID_SIZE))
        pygame.draw.rect(screen, self.body_color, head_rect)
        pygame.draw.rect(screen, BORDER_COLOR, head_rect, 1)

        # Затирание последнего сегмента:
        if self.last:
            last_rect = pygame.Rect(self.last, (GRID_SIZE, GRID_SIZE))
            pygame.draw.rect(screen, BOARD_BACKGROUND_COLOR, last_rect)

    def get_head_position(self):
        """Возвращает позицию головы змейки."""
        return self.positions[0]

    def reset(self):
        """Сбрасывает змейку в начальное состояние."""
        self.length = 1
        self.positions = [self.position]
        self.direction = RIGHT
        self.next_direction = None
        self.last = None
```
Дописал `main()`.
```
def main():
    """Запускает игру и содержит основной игровой цикл."""
    pygame.init()
    snake = Snake()
    apple = Apple()

    while True:
        clock.tick(SPEED)

        handle_keys(snake)
        snake.update_direction()
        snake.move()

        if snake.get_head_position() == apple.position:
            snake.length += 1
            apple.randomize_position()

        if snake.get_head_position() in snake.positions[1:]:
            snake.reset()

        screen.fill(BOARD_BACKGROUND_COLOR)
        snake.draw()
        apple.draw()
        pygame.display.update()


if __name__ == '__main__':
    main()
```

Результат:

<img width="635" height="509" alt="{D122624B-A01A-4A9F-B060-BC59B0117916}" src="https://github.com/user-attachments/assets/f744674d-be41-40e0-81b5-8c488a5cb64f" />

---

В конце подготовил файл `git add .`, зафиксировал `git commit -m "working snake"` и отправил `git push`.
