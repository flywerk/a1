# Flywerk Automation

Десктопное приложение на Python (PyQt6) с тремя независимыми вкладками:

1. **PagesAutoclick** — автокликер: задержка перед стартом, количество кликов, задержка между кликами.
2. **OpenChannels** — визуально находит синие ссылки «MAX» на экране (делает скриншот, ищет пиксели цвета ссылок) и кликает по каждой через Ctrl+Click, чтобы открыть в новой вкладке. Никакого DevTools, никакого JS — чистый визуальный клик.
3. **Progress** — четыре прогресс-бара: Кредит (500 000), Компьютер (300 000), Квартира (1 000 000), Общий (1 800 000). Кнопка «Добавить» прибавляет введённую сумму к выбранной цели. «Отменить» откатывает последнее добавление. **Прогресс сохраняется автоматически между запусками.**

Окно без системной рамки, со своим заголовком, перетаскиванием и растягиванием за края.

---

## 1. Запуск из исходников (для разработки)

```bash
# Создать и активировать виртуальное окружение
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# Установить зависимости
pip install -r requirements.txt

# Запустить
python main.py
```

---

## 2. Как пользоваться OpenChannels

1. Открой Chrome и перейди на страницу со списком каналов — например `https://maxstat.ru/catalog?limit=100&category_id=1`.
2. **Прокрути страницу так, чтобы ссылки MAX были видны на экране** (программа делает скриншот экрана и ищет синие ссылки визуально).
3. Перейди в приложение → вкладка **OpenChannels** → задай параметры:
   - **Задержка перед стартом (сек)** — время до начала (за это время переключись в Chrome).
   - **Количество каналов** — сколько ссылок MAX открыть.
   - **Задержка между действиями (мс)** — пауза между кликами.
4. Нажми **START**. На кнопке пойдёт зелёный обратный отсчёт 5→4→3→2→1.
5. **Пока идёт отсчёт — переключись в Chrome** на вкладку с каталогом (так Chrome окажется на переднем плане в момент скриншота).
6. После окончания отсчёта программа сама:
   - Делает скриншот экрана.
   - Находит все синие ссылки (MAX) по цвету пикселей.
   - Ctrl+кликает каждую — каждая ссылка откроется в новой вкладке.
7. **CANCEL** останавливает выполнение в любой момент.

> **Совет:** если на странице видно много синих элементов помимо MAX (иконки, кнопки навигации), прокрути страницу так, чтобы в видимой части было как можно меньше лишних синих элементов.

> **Важно про автокликер (PagesAutoclick):** библиотека `pyautogui` управляет настоящей мышью. Резкий перевод курсора в верхний левый угол экрана прерывает работу («failsafe»).

---

## 3. Сборка `.exe` для Windows через GitHub Actions

> Этот способ не требует ничего устанавливать локально — GitHub соберёт exe сам на своём Windows-сервере.

### Шаг 1. Создать репозиторий на GitHub

1. Зайди на [github.com](https://github.com) → **New repository**.
2. Назови репозиторий (например `flywerk-automation`), сделай **Private** или **Public** — как хочешь. **Без** `README` и `.gitignore` (они уже есть в проекте).
3. Нажми **Create repository**. GitHub покажет инструкцию с командами — скопируй SSH или HTTPS URL.

### Шаг 2. Запушить проект

Открой терминал в папке `desktop-app/` (или на уровень выше, если там всё лежит) и выполни:

```bash
git init
git add .
git commit -m "Initial commit: Flywerk Automation"
git branch -M main
git remote add origin https://github.com/<твой-username>/<repo-name>.git
git push -u origin main
```

### Шаг 3. Убедиться, что workflow лежит в репозитории

Файл `.github/workflows/build.yml` уже создан в проекте. Проверь, что он попал в репо:

```bash
git status
# Должна быть строка: .github/workflows/build.yml
```

Если нет — сделай коммит:

```bash
git add .github/
git commit -m "Add GitHub Actions workflow"
git push
```

### Шаг 4. Запустить сборку вручную

1. Перейди на GitHub → свой репозиторий → вкладка **Actions**.
2. Слева в списке нажми **Build Windows EXE**.
3. Справа нажми кнопку **Run workflow** → **Run workflow** (зелёная).
4. Прогон займёт 3–5 минут. После завершения нажми на него → внизу раздел **Artifacts** → скачай **FlywerkAutomation-windows**.
5. Внутри архива лежит `FlywerkAutomation.exe`.

### Автоматическая сборка при каждом релизе

Сборка также запускается автоматически при пуше тега `v*`:

```bash
git tag v1.0.0
git push --tags
```

---

## 4. Содержимое workflow (справка)

Файл `.github/workflows/build.yml` уже настроен правильно:

```yaml
name: Build Windows EXE

on:
  push:
    tags: ['v*']
  workflow_dispatch:

jobs:
  build:
    runs-on: windows-latest
    defaults:
      run:
        working-directory: desktop-app   # ← ключевой параметр
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pyinstaller
      - name: Build executable
        run: pyinstaller build.spec --clean --noconfirm
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: FlywerkAutomation-windows
          path: desktop-app/dist/FlywerkAutomation.exe
```

Параметр `working-directory: desktop-app` гарантирует, что `pyinstaller` видит `build.spec`, `main.py` и `app.ico` в нужной папке.

---

## 5. Структура проекта

```
desktop-app/
├── main.py             # вся логика и UI
├── requirements.txt    # зависимости
├── build.spec          # PyInstaller конфиг
├── app.ico             # иконка (встраивается в exe)
├── .gitignore
└── README.md

.github/
└── workflows/
    └── build.yml       # GitHub Actions: сборка exe на Windows
```

---

## 6. Где хранится сохранённый прогресс

Вкладка Progress сохраняет данные через QSettings:

- **Windows:** реестр `HKEY_CURRENT_USER\Software\Flywerk\FlywerkAutomation`
- **Linux / macOS:** файл `~/.config/Flywerk/FlywerkAutomation.conf`

Для полного сброса — удали ветку реестра или конфиг-файл.
