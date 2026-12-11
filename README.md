# md.Notepad
|||
|[1](file:///D:/work/NET10/md.notepad/photo_2026-12-11_13-25-24.jpg)| Переключение между **полноэкранным просмотром** и **редактором с окном PiP** |
| **`Ctrl+O`** | Открыть файл `.md` (также можно просто перетащить файл в окно) |

[Русская версия ниже ↓](#mdnotepad-ru)

**md.Notepad** is a lightweight, fast Markdown viewer and editor for Windows built with **.NET 10**, **Markdig**, and **Microsoft Edge WebView2**.

### Key Features
* **Live Picture-in-Picture Preview & Full-Screen View (`Ctrl+T`):** Edit Markdown with a resizable, scaled GitHub-style preview window pinned to the top-right corner (collapsible down to a compact corner square), or expand it to full screen (`1:1`) with a single shortcut.
* **Context-Aware Active Block Highlighting:** Subtly highlights the font color of only the active Markdown block at the cursor (fenced code blocks, tables, links, emphasis, headings, or list items) without cluttering the rest of the document.
* **Built-in Chromium Spellcheck (RU + EN):** Smooth, lag-free multilingual spellchecking right inside the editor.
* **Smart Dirty Indicator (`●`):** Shows unsaved state in the status bar and window title, automatically clearing when all edits are undone (`Ctrl+Z`) back to the original content.
* **Three Built-in Themes (`Settings → Style`):** **Light**, **Dark** (auto-detected from Windows), and a nostalgic **Norton Commander / Far Manager** theme.
* **No-Admin Windows Integration (`Settings`):** Switch UI language (**English / Русский**), associate `.md` files, and add a Start Menu shortcut directly from the menu—no installer or administrator rights required.
* **Clean Print & PDF Export (`Ctrl+P`):** Always prints on a crisp white page regardless of the active UI theme.
* **Fast Search (`Ctrl+F` / `F3`) & Zoom (`Ctrl++` / `Ctrl+-` / `Ctrl+0`):** Works seamlessly in both Edit and View modes.
* **Portable & Zero-Clutter:** Stores settings and preview dimensions in a human-readable `.ini` file (UTF-8 without BOM) alongside the executable, keeping user comments intact.

### Download & Installation
Grab the latest portable archive from the **[Releases](https://github.com/Arkady23/md.notepad/releases)** page:
* **`md.notepad-v<version>-win-x64-portable.zip`** — Standalone portable build. Extract it to any folder and run `md.notepad.exe`—no installer or administrator rights required.
* To associate `.md` files with the editor or create a Start Menu shortcut, use the **Settings** menu inside the app.

> **Requirements:** Windows 10/11 (x64), [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/).

---

<a name="mdnotepad-ru"></a>
## md.Notepad (RU)

**md.Notepad** — лёгкий и быстрый просмотрщик и редактор Markdown для Windows на базе **.NET 10**, **Markdig** и **Microsoft Edge WebView2**.

### Основные возможности
* **Живой предпросмотр и полный экран (`Ctrl+T`):** масштабируемое окно предпросмотра GitHub в правом верхнем углу (с возможностью свернуть до компактного квадрата) и мгновенный переход к режиму `1:1`.
* **Контекстная подсветка активного блока:** мягко подсвечивает цветом шрифта только текущий элемент Markdown под курсором (блоки кода, таблицы, ссылки, выделения, заголовки или списки), не перегружая весь остальной текст.
* **Встроенная проверка орфографии Chromium (RU + EN):** мультиязычная проверка правописания без задержек.
* **Умный индикатор изменений (`●`):** отображает наличие несохранённых правок в строке состояния и заголовке окна, автоматически сбрасываясь при полном откате по `Ctrl+Z` к исходному тексту.
* **Три стиля оформления (`Настройки → Стиль`):** **Светлый**, **Тёмный** (автоопределение из Windows) и стиль **Norton** в духе Norton Commander / Far Manager.
* **Интеграция с Windows без прав администратора (`Настройки`):** выбор языка (**Русский / English**), ассоциация `.md`-файлов и создание ярлыка в меню «Пуск».
* **Печать и экспорт в PDF (`Ctrl+P`):** всегда печатает на белом фоне независимо от темы.
* **Быстрый поиск (`Ctrl+F` / `F3`) и масштаб (`Ctrl++` / `Ctrl+-` / `Ctrl+0`):** работа в обоих режимах.
* **Портативность:** сохранение настроек в читаемом `.ini`-файле (UTF-8 без BOM) рядом с исполняемым файлом.

### Скачивание и установка
Готовая портативная сборка доступна в разделе **[Releases](https://github.com/Arkady23/md.notepad/releases)**:
* **`md.notepad-v<version>-win-x64-portable.zip`** — автономный портативный архив. Распакуйте в любую удобную папку и запустите `md.notepad.exe` — установка и права администратора не требуются.
* Привязать файлы `.md` и добавить ярлык в меню «Пуск» можно прямо из пункта меню **Настройки** внутри программы.

> **Требования:** Windows 10/11 (x64), [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/).

---

### Author / Разработка
* **A.Kornienko** (with AI assistance from Google) — 2026

### Changelog / История изменений

* **v0.0.2.0** *(December 2026 / Декабрь 2026)* — Faster startup via parallel WebView2 initialization and ReadyToRun compilation, separate highlighting for blockquotes (`--mk-quote`), and inner element highlighting inside tables. / Ускорен запуск за счёт параллельной инициализации WebView2 и ReadyToRun-компиляции, добавлена отдельная подсветка цитат и вложенных элементов внутри таблиц.
* **v0.0.1.1** *(December 2026 / Декабрь 2026)* — Added context-aware active Markdown block highlighting, smart dirty indicator (`●`) with full undo reset, and proper Windows DPI/font scaling. / Добавлена контекстная подсветка активного блока Markdown, индикатор изменений (`●`) со сбросом при полном откате по `Ctrl+Z` и масштабирование под настройки Windows.  
* **v0.0.0.0** *(December 2026 / Декабрь 2026)* — Initial release: Markdown viewer & editor with live PiP preview, Chromium spellcheck, Light/Dark/Norton themes, and PDF export. / Первый релиз: просмотрщик и редактор Markdown с живым окном предпросмотра (PiP), проверкой орфографии Chromium, темами Светлая/Тёмная/Norton и экспортом в PDF.
