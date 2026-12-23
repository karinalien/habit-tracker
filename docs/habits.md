# Документация

<!-- task-manager:d237c3903c7fed57fb7f61cf7028e0e747c4a583ed9d79ba6c5b1efabec785a0:start -->
## src/habits.js

API для трекинга привычек с методами добавления, завершения и получения списка. Предоставляет объекты привычек с уникальными ID и датами выполнения, поддерживает валидацию и клонирование данных.

**Аргументы.** add(title: string): Habit, complete(id: string, date: string): Habit, list(): Habit\[\]

**Результат.** add: возвращает клон объекта привычки с полными данными, complete: возвращает клон обновленного объекта привычки с добавленной датой, list: возвращает массив клонов всех привычек

**Ошибки.** add: бросает Error при пустом или невалидном названии, complete: бросает Error при отсутствии привычки, невалидной дате или несуществующей дате

**Пример из корня репозитория.**

~~~
// Включает все необходимые импорты и объявления
const { HabitTracker } = require('./src/habits.js');
const tracker = new HabitTracker();

// Добавляем первую привычку
const habit1 = tracker.add('Чтение');
console.log('Идентификатор:', habit1.id);

// Завершаем первую привычку
const updatedHabit1 = tracker.complete(habit1.id, '2024-01-15');

// Добавляем вторую привычку
const habit2 = tracker.add('Медитация');

// Завершаем вторую привычку
const updatedHabit2 = tracker.complete(habit2.id, '2024-01-15');

// Получаем список всех привычек
const allHabits = tracker.list();
console.log(allHabits.length, 'привычек в списке');
~~~

<!-- task-manager:d237c3903c7fed57fb7f61cf7028e0e747c4a583ed9d79ba6c5b1efabec785a0:end -->
