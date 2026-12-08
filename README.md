# md.notepad

[Русская версия ниже ↓](#mdnotepad-ru)

**md.notepad** is a lightweight, fast Markdown viewer and editor for Windows built with **.NET 10**, **Markdig**, and **Microsoft Edge WebView2**.

### Key Features
* **Live Picture-in-Picture Preview & Full-Screen View (`Ctrl+T`):** Edit Markdown with a resizable, scaled GitHub-style preview window pinned to the top-right corner, or expand it to full screen (`1:1`) with a single shortcut.
* **Built-in Chromium Spellcheck (RU + EN):** Smooth, lag-free multilingual spellchecking right inside the editor.
* **Three Built-in Themes (`View → Style`):** **Light**, **Dark** (auto-detected from Windows), and a nostalgic **Norton Commander / Far Manager** theme.
* **Clean Print & PDF Export (`Ctrl+P`):** Always prints on a crisp white page regardless of the active UI theme.
* **Fast Search (`Ctrl+F` / `F3`) & Zoom (`Ctrl++` / `Ctrl+-` / `Ctrl+0`):** Works seamlessly in both Edit and View modes.
* **Portable & Zero-Clutter:** Stores settings and preview dimensions in a human-readable `.ini` file (UTF-8 without BOM) alongside the executable, keeping user comments intact.

### Download & Installation
Grab the latest release from the **[Releases](https://github.com)** page:
* **`md.notepad-v0.0.0.0-win-x64.msi`** — Per-user Windows installer (`%LocalAppData%\Programs\md.notepad`, no admin rights required, registers `.md` file association and Start Menu shortcut).
* **`md.notepad-v0.0.0.0-win-x64-portable.zip`** — Standalone portable archive (extract and run).

> **Requirements:** Windows 10/11 (x64), [.NET 10 Desktop Runtime](https://microsoft.com), and Microsoft Edge WebView2 Runtime (pre-installed on Windows 10/11).

---

<a name="mdnotepad-ru"></a>
## md.notepad (RU)

**md.notepad** — лёгкий и быстрый просмотрщик и редактор Markdown для Windows на базе **.NET 10**, **Markdig** и **Microsoft Edge WebView2**.

### Основные возможности
* **Живой предпросмотр (Picture-in-Picture) и полноэкранный режим (`Ctrl+T`):** редактирование текста с масштабируемым окном предпросмотра GitHub в правом верхнем углу (размер легко меняется за левую, нижнюю сторону или угол) и мгновенным разворотом на весь экран (`1:1`).
* **Встроенная проверка орфографии Chromium (RU + EN):** быстрая мультиязычная проверка правописания без тормозов при прокрутке.
* **Три стиля оформления (`Вид → Стиль`):** **Светлый**, **Тёмный** (подхватывается из настроек Windows) и классический **Norton** в духе Norton Commander / Far Manager.
* **Печать и экспорт в PDF (`Ctrl+P`):** печать всегда выполняется на чистом белом листе независимо от выбранной темы оформления.
* **Быстрый поиск (`Ctrl+F` / `F3`) и масштаб (`Ctrl++` / `Ctrl+-` / `Ctrl+0`):** единые горячие клавиши и плавная прокрутка к найденному фрагменту в обоих режимах.
* **Портативность:** все настройки, размеры окна предпросмотра и история последних 10 файлов хранятся в прозрачном `.ini`-файле (UTF-8 без BOM) рядом с программой с сохранением пользовательских комментариев.

### Скачивание и установка
Готовые сборки доступны в разделе **[Releases](https://github.com)**:
* **`md.notepad-v0.0.0.0-win-x64.msi`** — установщик для текущего пользователя (`%LocalAppData%\Programs\md.notepad`, без прав администратора, с регистрацией ассоциации `.md` и ярлыком в меню «Пуск»).
* **`md.notepad-v0.0.0.0-win-x64-portable.zip`** — портативная версия в архиве.

---

### Author / Разработка
* **A.Kornienko** (with AI assistance from Google) — 2026
