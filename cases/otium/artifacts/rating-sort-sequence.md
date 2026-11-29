# Otium — последовательность запросов

Фрагмент диаграммы из проекта. Web Server собирает данные о фильмах и сериалах в общую выдачу.

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant Web as Web Server
    participant Films as Films Server
    participant Series as Series Server
    User->>UI: Выбирает фильтры и сортировку
    UI->>Web: GET /content/list
    par Фильмы
        Web->>Films: GET /films/list
        Films-->>Web: Список фильмов и оценки
    and Сериалы
        Web->>Series: GET /series/list
        Series-->>Web: Список сериалов и оценки
    end
    Web->>Web: Объединяет списки, фильтрует и сортирует
    Web-->>UI: Отсортированный список
    UI-->>User: Показывает результат
```

[Назад к кейсу Otium](../README.md)
