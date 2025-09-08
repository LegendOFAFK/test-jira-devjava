
1. **Assign user error**
   - Проблема: передавался userKey, а API ожидал корректный идентификатор.
   - Решение: переименовал в assigneeKey, так же поправил DTO и JS.

2. **Close button unreliable**
   - Проблема: обработчик навешивался не всегда.
   - Решение: переписал через делегирование AJS.toInit` + `jQuery("body").on(...).

## Implemented Tasks
  - Добавил метод REST `/updateSummary` для изменения Summary.
  - Сделал валидацию длины summary (5–100 символов).
  - На фронте подключил кнопку "Update" к новому REST.


## UI/UX Fixes
  - Кнопка "Assign to User" стала `aui-button-primary`.
  - Кнопка перенесена направо (`text-align: right` / `aui-buttons`).


