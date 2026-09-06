[Главная](https://github.com/Informativus/telegravim/wiki/Home) · [Управление](https://github.com/Informativus/telegravim/wiki/Vim-Keymap) · [UI и JSON](https://github.com/Informativus/telegravim/wiki/Vim-Configuration) · [Все параметры](https://github.com/Informativus/telegravim/wiki/Vim-Settings-Reference)

# Справочник параметров Vim

Все 37 параметров: назначение, название в UI, тип, ограничения и значение по умолчанию.

| Параметр | Тип |
| --- | --- |
| [`vim-keymap`](#vim-keymap) | `boolean` |
| [`vim-keymap-escape-closes-composer`](#vim-keymap-escape-closes-composer) | `boolean` |
| [`vim-keymap-scroll-step`](#vim-keymap-scroll-step) | `integer` |
| [`vim-keymap-hold-scroll-speed`](#vim-keymap-hold-scroll-speed) | `integer` |
| [`vim-keymap-hint-size`](#vim-keymap-hint-size) | `integer` |
| [`vim-keymap-hint-alphabet`](#vim-keymap-hint-alphabet) | `string` |
| [`vim-keymap-compose-cursor-style`](#vim-keymap-compose-cursor-style) | `string` |
| [`vim-keymap-compose-cursor-width`](#vim-keymap-compose-cursor-width) | `integer` |
| [`vim-keymap-compose-cursor-height`](#vim-keymap-compose-cursor-height) | `integer` |
| [`vim-keymap-compose-cursor-blink`](#vim-keymap-compose-cursor-blink) | `integer` |
| [`vim-keymap-key-toggle-mode`](#vim-keymap-key-toggle-mode) | `string` |
| [`vim-keymap-key-cancel-reply`](#vim-keymap-key-cancel-reply) | `string` |
| [`vim-keymap-key-cancel-edit`](#vim-keymap-key-cancel-edit) | `string` |
| [`vim-keymap-key-help`](#vim-keymap-key-help) | `string` |
| [`vim-keymap-key-scroll-down`](#vim-keymap-key-scroll-down) | `string` |
| [`vim-keymap-key-scroll-up`](#vim-keymap-key-scroll-up) | `string` |
| [`vim-keymap-key-jump-bottom`](#vim-keymap-key-jump-bottom) | `string` |
| [`vim-keymap-key-copy-message`](#vim-keymap-key-copy-message) | `string` |
| [`vim-keymap-key-select-message-text`](#vim-keymap-key-select-message-text) | `string` |
| [`vim-keymap-key-reply-to-message`](#vim-keymap-key-reply-to-message) | `string` |
| [`vim-keymap-key-edit-message`](#vim-keymap-key-edit-message) | `string` |
| [`vim-keymap-key-delete-message`](#vim-keymap-key-delete-message) | `string` |
| [`vim-keymap-key-focus-hints`](#vim-keymap-key-focus-hints) | `string` |
| [`vim-keymap-key-open-chat-hints`](#vim-keymap-key-open-chat-hints) | `string` |
| [`vim-keymap-key-chat-preview`](#vim-keymap-key-chat-preview) | `string` |
| [`vim-keymap-key-search`](#vim-keymap-key-search) | `string` |
| [`vim-keymap-key-global-search`](#vim-keymap-key-global-search) | `string` |
| [`vim-keymap-key-undo`](#vim-keymap-key-undo) | `string` |
| [`vim-keymap-key-redo`](#vim-keymap-key-redo) | `string` |
| [`vim-keymap-key-next-chat`](#vim-keymap-key-next-chat) | `string` |
| [`vim-keymap-key-previous-chat`](#vim-keymap-key-previous-chat) | `string` |
| [`vim-keymap-key-next-folder`](#vim-keymap-key-next-folder) | `string` |
| [`vim-keymap-key-previous-folder`](#vim-keymap-key-previous-folder) | `string` |
| [`vim-keymap-key-emoji-panel`](#vim-keymap-key-emoji-panel) | `string` |
| [`vim-keymap-key-focus-chat`](#vim-keymap-key-focus-chat) | `string` |
| [`vim-keymap-key-focus-emoji`](#vim-keymap-key-focus-emoji) | `string` |
| [`vim-keymap-key-call`](#vim-keymap-key-call) | `string` |

### `vim-keymap`

UI: **Vim keymap**.

Включает Vim-навигацию. false отключает Vim-обработчики, но не удаляет остальные настройки. Поля ввода сохраняют обычный набор текста.

Тип: `boolean`. Значение по умолчанию и пример:

```json
{
    "vim-keymap": true
}
```

### `vim-keymap-escape-closes-composer`

UI: **Vim Esc closes composer state**.

Разрешает Esc сначала отменить ответ, редактирование, пересылку и другое временное состояние редактора сообщения, а затем менять режим Vim. Отдельные привязки отмены ответа и редактирования действуют независимо от этого переключателя.

Тип: `boolean`. Значение по умолчанию и пример:

```json
{
    "vim-keymap-escape-closes-composer": true
}
```

### `vim-keymap-scroll-step`

UI: **Vim scroll step**.

Шаг одиночного нажатия клавиши прокрутки, в пикселях. Относится к чату и прокручиваемым модалкам; содержимое, которое помещается целиком, прокручивать некуда.

Тип: `integer`. Диапазон: 80–1800. Значение по умолчанию и пример:

```json
{
    "vim-keymap-scroll-step": 180
}
```

### `vim-keymap-hold-scroll-speed`

UI: **Vim hold scroll speed**.

Скорость удерживаемой прокрутки чата, в пикселях в секунду. Не является длительностью анимации или шагом одиночного нажатия.

Тип: `integer`. Диапазон: 600–16000. Значение по умолчанию и пример:

```json
{
    "vim-keymap-hold-scroll-speed": 3200
}
```

### `vim-keymap-hint-size`

UI: **Vim hint letter size**.

Размер шрифта буквенных подсказок, в пунктах QFont. Большие значения требуют больше места возле целей.

Тип: `integer`. Диапазон: 10–24. Значение по умолчанию и пример:

```json
{
    "vim-keymap-hint-size": 13
}
```

### `vim-keymap-hint-alphabet`

UI: **Vim hint buttons language**.

Алфавит меток: russian: русские буквы, english: латинские буквы и знаки. Не меняет раскладку клавиатуры или привязки команд. Метки удлиняются только при нехватке коротких.

Тип: `string`. Допустимые значения: `russian`, `english`. Значение по умолчанию и пример:

```json
{
    "vim-keymap-hint-alphabet": "russian"
}
```

### `vim-keymap-compose-cursor-style`

UI: **Vim compose cursor style**.

Форма курсора в поле сообщения в режиме просмотра: block: блок символа, bar: вертикальная черта, underline: подчёркивание. Не меняет системный курсор в режиме ввода.

Тип: `string`. Допустимые значения: `block`, `bar`, `underline`. Значение по умолчанию и пример:

```json
{
    "vim-keymap-compose-cursor-style": "block"
}
```

### `vim-keymap-compose-cursor-width`

UI: **Vim compose cursor width**.

Ширина курсора поля сообщения, в пикселях. Блочный курсор подстраивается под символ; эта величина не задаёт ширину букв текста.

Тип: `integer`. Диапазон: 1–30. Значение по умолчанию и пример:

```json
{
    "vim-keymap-compose-cursor-width": 5
}
```

### `vim-keymap-compose-cursor-height`

UI: **Vim compose cursor height**.

Высота курсора поля сообщения, в процентах высоты строки. Не изменяет размер самого текста.

Тип: `integer`. Диапазон: 20–100. Значение по умолчанию и пример:

```json
{
    "vim-keymap-compose-cursor-height": 100
}
```

### `vim-keymap-compose-cursor-blink`

UI: **Vim compose cursor blink**.

Интервал мигания курсора поля сообщения, в миллисекундах. 0 отключает мигание и оставляет курсор видимым постоянно.

Тип: `integer`. Диапазон: 0–2000. Значение по умолчанию и пример:

```json
{
    "vim-keymap-compose-cursor-blink": 0
}
```

### `vim-keymap-key-toggle-mode`

UI: **Vim key: toggle mode**.

Переключение режима ввода и режима просмотра. Esc сначала обрабатывает открытые подсказки, вложенные окна и отмену состояния редактора; это не безусловное закрытие всего интерфейса.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-toggle-mode": "Esc"
}
```

### `vim-keymap-key-cancel-reply`

UI: **Vim key: cancel reply**.

Отмена текущего ответа на сообщение. При назначении Esc отмена ответа имеет приоритет перед переключением режима.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-cancel-reply": "Esc"
}
```

### `vim-keymap-key-cancel-edit`

UI: **Vim key: cancel edit**.

Отмена редактирования отправленного сообщения. Пустая строка отключает отдельную команду, но общий переключатель обработки Esc может по-прежнему отменять редактирование.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-cancel-edit": ""
}
```

### `vim-keymap-key-help`

UI: **Vim key: help**.

Открывает краткую справку по командам Vim и журнал последних клавиш. Полное руководство находится в файле docs/vim-keymap.md и Wiki проекта.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-help": "?"
}
```

### `vim-keymap-key-scroll-down`

UI: **Vim key: scroll down**.

Прокрутка вниз в режиме просмотра. В модалках действует вне редактируемых полей независимо от режима чата за окном. В поле ввода j остаётся буквой.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-scroll-down": "j, о"
}
```

### `vim-keymap-key-scroll-up`

UI: **Vim key: scroll up**.

Прокрутка вверх; правила режима и полей ввода такие же, как у прокрутки вниз.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-scroll-up": "k, л"
}
```

### `vim-keymap-key-jump-bottom`

UI: **Vim key: jump to bottom**.

Выполняет действие нижней угловой кнопки чата: переход к актуальной позиции или возврат по истории переходов. Это не просто прокрутка до конца загруженных сообщений.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-jump-bottom": "Ctrl+G, Ctrl+п"
}
```

### `vim-keymap-key-copy-message`

UI: **Vim key: copy message hints**.

Показывает метки для копирования сообщений. Выбранное сообщение копируется с учётом ограничений чата; фотографии копируются как изображение после загрузки. В выделенном тексте y имеет свою контекстную роль.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-copy-message": "y, н"
}
```

### `vim-keymap-key-select-message-text`

UI: **Vim key: select message text hints**.

Показывает метки текстовых сообщений. После выбора можно двигаться по тексту без ввода, включить visual клавишей v и скопировать выделение клавишей y.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-select-message-text": "Ctrl+Shift+V, Ctrl+Shift+м"
}
```

### `vim-keymap-key-reply-to-message`

UI: **Vim key: reply hints**.

Показывает метки сообщений для ответа. Выбор метки открывает ответ на конкретное сообщение.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-reply-to-message": "r, к"
}
```

### `vim-keymap-key-edit-message`

UI: **Vim key: edit message hints**.

Показывает метки сообщений, которые разрешено редактировать. Обычно это доступные для редактирования собственные сообщения.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-edit-message": "e, у"
}
```

### `vim-keymap-key-delete-message`

UI: **Vim key: delete message hints**.

Показывает метки сообщений для удаления. Выбор ведёт к штатному действию Telegram с его проверками и подтверждением; JSON не обходит ограничения доступа.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-delete-message": "d, в"
}
```

### `vim-keymap-key-focus-hints`

UI: **Vim key: focus/link hints**.

Показывает метки ссылок, медиа и доступных элементов интерфейса, включая верхнюю панель воспроизведения. Кнопка получает фокус, Enter активирует её. Вложенные окна ограничивают набор целей своим содержимым.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-focus-hints": "f, а"
}
```

### `vim-keymap-key-open-chat-hints`

UI: **Vim key: open chat hints**.

Показывает метки видимых чатов для обычного открытия. В отличие от предпросмотра, обычное открытие может отметить чат прочитанным.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-open-chat-hints": "o, щ"
}
```

### `vim-keymap-key-chat-preview`

UI: **Vim key: chat preview hints**.

Показывает метки чатов для предпросмотра без прочтения. На macOS физический Ctrl+V отличается от Cmd+V: Cmd+V остаётся вставкой из буфера.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-chat-preview": "Ctrl+V, Ctrl+м"
}
```

### `vim-keymap-key-search`

UI: **Vim key: search in navigation mode**.

Открывает поиск в режиме просмотра. Внутри перемещения или выделения текста символ / имеет контекстную роль начала строки; привязка не отменяет эту роль.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-search": "/"
}
```

### `vim-keymap-key-global-search`

UI: **Vim key: global search**.

Фокусирует глобальный поиск. Можно перечислить варианты для обеих раскладок и модификаторов; в активном поле поиска текстовые буквы не используются для навигации по результатам.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-global-search": "Ctrl+F, Ctrl+а, Cmd+Shift+F, Cmd+Shift+а, Ctrl+Shift+F, Ctrl+Shift+а"
}
```

### `vim-keymap-key-undo`

UI: **Vim key: undo compose text**.

Отменяет изменение текста в редакторе сообщения в режиме просмотра. Не отменяет отправку, удаление сообщения или действия над чатом.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-undo": "u, г"
}
```

### `vim-keymap-key-redo`

UI: **Vim key: redo compose text**.

Повторяет отменённое изменение текста редактора сообщения. Не является повторной отправкой сообщения.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-redo": "Ctrl+R, Ctrl+к"
}
```

### `vim-keymap-key-next-chat`

UI: **Vim key: next chat**.

Переход к следующему чату в текущем списке. Не меняет папку; Shift может расширять шаг там, где это поддерживает навигация чатов.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-next-chat": "Ctrl+J, Ctrl+о"
}
```

### `vim-keymap-key-previous-chat`

UI: **Vim key: previous chat**.

Переход к предыдущему чату в текущем списке. Позиция вычисляется относительно выбранного чата.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-previous-chat": "Ctrl+K, Ctrl+л"
}
```

### `vim-keymap-key-next-folder`

UI: **Vim key: next folder**.

Следующая папка чатов в соответствующем контексте. В модалках Tab сохраняет приоритет обхода элементов интерфейса, а в панелях может переключать их вкладки.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-next-folder": "Tab"
}
```

### `vim-keymap-key-previous-folder`

UI: **Vim key: previous folder**.

Предыдущая папка чатов. Shift+Tab в модалках обходит доступные элементы в обратном порядке.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-previous-folder": "Shift+Tab"
}
```

### `vim-keymap-key-emoji-panel`

UI: **Vim key: emoji panel**.

Открывает панель эмодзи и стикеров. По умолчанию отдельная команда отключена, чтобы не конфликтовать с другими сочетаниями.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-emoji-panel": ""
}
```

### `vim-keymap-key-focus-chat`

UI: **Vim key: focus chat**.

Возвращает фокус из панели эмодзи и стикеров в чат. В просмотрщике медиа и истории страниц Ctrl+H может выполнять контекстное действие влево или назад.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-focus-chat": "Ctrl+H, Ctrl+р"
}
```

### `vim-keymap-key-focus-emoji`

UI: **Vim key: focus emoji**.

Переносит фокус в панель эмодзи и стикеров. В других контекстах Ctrl+L может выполнять действие вправо или вперёд.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-focus-emoji": "Ctrl+L, Ctrl+д"
}
```

### `vim-keymap-key-call`

UI: **Vim key: call**.

Вызывает штатное действие звонка из текущего чата. Доступность и дальнейшие подтверждения определяются Telegram.

Тип: `string`. Сочетания клавиш; пустая строка отключает команду. Значение по умолчанию и пример:

```json
{
    "vim-keymap-key-call": "Ctrl+T, Ctrl+е"
}
```
