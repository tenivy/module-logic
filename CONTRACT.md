# Контракт модуля module-logic

## Описание
Модуль отвечает за бизнес-логику проекта: валидацию данных, расчёт приоритетов задач и проверку статусов. Не взаимодействует с базой данных напрямую.

## Функции

### validateTask(task)
- **Параметры:** 
  - task (object) — объект задачи (поля: title, deadline, priority)
- **Возвращает:** boolean — true если задача корректна, false если есть ошибки
- **Пример:** `validateTask({title: "Lab", deadline: "2026-05-01", priority: 5})`

### calculatePriority(deadline, importance)
- **Параметры:** 
  - deadline (string) — дата дедлайна (формат YYYY-MM-DD)
  - importance (number) — важность от 1 до 5
- **Возвращает:** number — итоговый приоритет от 1 до 10
- **Пример:** `calculatePriority("2026-05-01", 4)`

### checkStatus(task)
- **Параметры:** 
  - task (object) — объект задачи
- **Возвращает:** string — статус задачи ("new", "in_progress", "completed", "overdue")
- **Пример:** `checkStatus({title: "Lab", deadline: "2026-05-01", status: "new"})`

## Версия контракта
v1.0