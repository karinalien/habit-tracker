# Документация

<!-- task-manager:d237c3903c7fed57fb7f61cf7028e0e747c4a583ed9d79ba6c5b1efabec785a0:start -->
## src/habits.js

Класс HabitTracker предоставляет функционал для отслеживания привычек: добавление, отметка выполнения, список всех привычек. Поддерживает валидацию названия и даты, сохраняет отсортированные даты выполнения.

**Аргументы.** title (string): название привычки, должно быть непустым. id (string): идентификатор привычки, возвращается randomUUID при добавлении. date (string): дата в формате YYYY-MM-DD, должна быть валидной.

**Результат.** Метод add возвращает объект привычки с id, title и пустым массивом completedDates. Метод complete возвращает обновленный объект привычки с добавленной датой. Метод list возвращает массив копий всех объектов привычек.

**Пример.**

~~~
const tracker = new HabitTracker();
const habit = tracker.add("Вода");
const updated = tracker.complete(habit.id, "2024-12-14");
const all = tracker.list();
~~~

<!-- task-manager:d237c3903c7fed57fb7f61cf7028e0e747c4a583ed9d79ba6c5b1efabec785a0:end -->
