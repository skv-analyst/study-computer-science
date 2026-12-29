# структура и публикация учебного проекта

Цель: один публичный Git-репозиторий для конспектов, практических
заданий и небольших проектов по изучению computer science и Red Team.
Документация собирается в сайт с помощью **Zensical**, а GitHub Pages
обновляется автоматически после `git push` в `main`.

> Важно: публичный репозиторий виден всем. Не добавляй в него пароли,
> токены, приватные ключи, реальные учётные данные, дампы с
> персональными данными, конфигурации с секретами и результаты
> тестирования чужих систем. Практикуйся только на собственном
> оборудовании и системах, где у тебя есть разрешение.

## 1. Предлагаемая структура

``` text
study-red-team/
├── docs/                       # Материалы, которые попадут в опубликованную книгу
│   ├── index.md
│   ├── computer-science/
│   │   └── code/
│   │       ├── index.md
│   │       └── computer-building.md
│   ├── foundations/
│   │   ├── linux/
│   │   └── networking/
│   ├── security/
│   ├── tools/
│   └── assets/                 # Картинки и схемы для документации
│
├── projects/                   # Самостоятельные проекты и исходный код
│   ├── python/
│   ├── c/
│   ├── bash/
│   └── powershell/
│
├── labs/                       # Практические лабораторные работы
├── scripts/                    # Общие вспомогательные скрипты
├── .github/
│   └── workflows/
│       └── deploy-docs.yml
├── .gitignore
├── zensical.toml
└── README.md
```

Необязательно создавать все каталоги заранее. Добавляй их тогда, когда
появится реальный материал.

**Разделение простое:**

-   `docs/` --- объяснения, конспекты, схемы, команды и ссылки. Это
    источник опубликованной книги.
-   `projects/` --- полноценный код. У каждого самостоятельного проекта
    могут быть собственные зависимости и инструкции.
-   `labs/` --- описания практических заданий и результаты
    экспериментов.
-   `scripts/` --- общие утилиты, не относящиеся к одному проекту.

Языки программирования не нужно разделять по Git-веткам. Python, C, Bash
и другие технологии спокойно живут в разных каталогах одной ветки
`main`.

## 2. Установка Zensical через uv

Нужны Git, Python и `uv`. В корне репозитория создай Python-проект и
добавь Zensical как зависимость разработки:

``` bash
mkdir study-red-team
cd study-red-team

git init
uv init --bare
uv add --dev zensical
```

`uv init --bare` создаёт минимальную конфигурацию проекта без стартового
Python-файла. `uv add --dev` записывает Zensical в `pyproject.toml` и
фиксирует зависимости в `uv.lock`.

Создай начальную структуру сайта:

``` bash
uv run zensical new .
```

Если команда спросит о перезаписи уже существующих файлов, не соглашайся
автоматически: сначала проверь, что именно будет заменено.

После создания проекта основные команды:

``` bash
# Локальный сервер с автоматическим обновлением страницы
uv run zensical serve

# Сборка статического сайта
uv run zensical build
```

Локальный адрес обычно показывается в терминале (по умолчанию
`http://127.0.0.1:8000/`). Для обычной работы достаточно `serve`;
отдельно запускать `build` перед каждым коммитом не требуется.

## 3. Минимальная конфигурация Zensical

Zensical использует `zensical.toml`. Ниже --- небольшой стартовый
пример. Если `zensical new .` уже создал такой файл, аккуратно объедини
настройки, а не заменяй его вслепую.

``` toml
[project]
site_name = "Study: Red Team"
site_description = "Личные учебные конспекты и практические проекты"
site_author = "Константин Самсонов"
docs_dir = "docs"
site_dir = "site"

[project.theme]
language = "ru"
features = [
  "navigation.sections",
  "navigation.expand",
  "search.highlight",
  "content.code.copy",
]

[project.markdown_extensions]
admonition = {}
pymdownx.details = {}
pymdownx.superfences = {}
pymdownx.tabbed = { alternate_style = true }
attr_list = {}
tables = {}
footnotes = {}

[project.markdown_extensions.toc]
permalink = true
```

Примеры оформления в Markdown:

```` markdown
!!! note "Заметка"
    Это информационный блок.

!!! warning "Внимание"
    Проверь условия эксперимента перед запуском.

??? question "Почему это работает?"
    Ответ можно свернуть и развернуть.

=== "Linux"
    ```bash
    uname -a
    ```

=== "macOS"
    ```bash
    uname -a
    ```
````

Вложенные блоки кода внутри вкладок и admonitions должны иметь
правильные отступы. Дополнительные возможности и синтаксис смотри в
документации Zensical и Python Markdown Extensions.

## 4. Первый учебный материал: книга «Код» Петцольда

Для начала можно завести отдельную страницу:

``` text
docs/
└── computer-science/
    └── code/
        ├── index.md
        └── computer-building.md
```

`docs/computer-science/code/index.md`:

``` markdown
# Код. Чарльз Петцольд

Мои заметки по мере чтения книги «Код. Тайный язык информатики».

## Зачем я читаю эту книгу

Хочу разобраться в базовых принципах представления информации,
логических схем, двоичной арифметики и устройства компьютера.

## Конспекты

- [Сборка компьютера](computer-building.md)
```

`docs/computer-science/code/computer-building.md`:

``` markdown
# Сборка компьютера

## Что изучаю

Кратко опиши идею главы своими словами.

## Основные понятия

- **Понятие:** объяснение своими словами.
- **Вопрос:** что пока осталось непонятным?

## Как я это понял

Собственное объяснение, аналогия или схема.

## Практика и наблюдения

Что попробовал, что получилось, какие возникли ошибки.

## Вопросы на повторение

??? question "Почему компьютеру нужен тактовый сигнал?"
    Запиши здесь ответ после того, как разберёшься.

## Что изучить дальше

- Ссылка на следующую тему.
```

Не переписывай книгу целиком: фиксируй собственное понимание, вопросы,
схемы и результаты практики. Если добавляешь цитату, используй короткий
фрагмент и указывай страницу и издание.

## 5. Git и автоматическая публикация на GitHub Pages

### Создай репозиторий

1.  На GitHub создай публичный репозиторий с именем `study-red-team`.
2.  Не добавляй на GitHub README, `.gitignore` или лицензию, если уже
    создал эти файлы локально.
3.  Подключи удалённый репозиторий и отправь первую версию:

``` bash
git add .
git commit -m "Initial study repository"
git branch -M main
git remote add origin https://github.com/ВАШ_GITHUB_USERNAME/study-red-team.git
git push -u origin main
```

Замени `ВАШ_GITHUB_USERNAME` на свой GitHub username.

### Добавь GitHub Actions

Создай `.github/workflows/deploy-docs.yml`:

``` yaml
name: Deploy documentation

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install uv
        uses: astral-sh/setup-uv@v6
        with:
          enable-cache: true

      - name: Install dependencies
        run: uv sync --locked

      - name: Build site
        run: uv run zensical build --clean

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: site

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Workflow использует зафиксированные зависимости из `uv.lock`, собирает
сайт в `site/` и передаёт результат GitHub Pages. Версии GitHub Actions
со временем могут обновляться; перед использованием проверяй актуальные
рекомендации GitHub и Zensical.

### Включи GitHub Pages

В настройках репозитория:

1.  Открой **Settings → Pages**.
2.  В разделе **Build and deployment** выбери **Source: GitHub
    Actions**.
3.  Сохрани настройки.

После этого каждый push в `main` будет запускать workflow. Когда сборка
и публикация завершатся успешно, сайт будет доступен по адресу:

``` text
https://ВАШ_GITHUB_USERNAME.github.io/study-red-team/
```

Если workflow завершился ошибкой, открой вкладку **Actions** репозитория
и посмотри лог упавшего шага.

## 6. `.gitignore` для публичного учебного монорепозитория

Создай `.gitignore` в корне:

``` gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
.venv/
venv/
.env
.env.*
!.env.example
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
dist/
build/
*.egg-info/

# uv / локальные окружения
.python-version.local

# C / C++
*.o
*.a
*.so
*.dylib
*.dll
*.exe
*.out
cmake-build-*/
CMakeFiles/
CMakeCache.txt

# macOS
.DS_Store

# Editors
.idea/
.vscode/
*.swp
*.swo

# Zensical generated site
/site/

# Logs and temporary files
*.log
tmp/
temp/

# Secrets and local configuration
.env
.env.*
!.env.example
secrets/
```

`.gitignore` --- это защита от случайного добавления файлов, а не
механизм защиты секретов. Перед публикацией проверяй `git status` и
содержимое коммитов. Если секрет уже попал в Git, удали его из истории
при необходимости и обязательно отзови/замени сам секрет.

## 7. Повседневный цикл работы

``` bash
# 1. Перейти в проект
cd study-red-team

# 2. Запустить локальную документацию
uv run zensical serve

# 3. Редактировать Markdown и проверять результат в браузере

# 4. Сохранить изменения
git add .
git commit -m "Add notes about computer architecture"

# 5. Опубликовать
git push
```

После push GitHub Actions автоматически соберёт и опубликует обновлённую
книгу.

## Полезные ссылки

-   [Zensical --- документация](https://zensical.org/)
-   [Zensical --- установка](https://zensical.org/docs/get-started/)
-   [Zensical --- настройка](https://zensical.org/docs/setup/)
-   [uv --- документация](https://docs.astral.sh/uv/)
-   [GitHub Pages --- публикация через
    Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
-   [GitHub Actions ---
    документация](https://docs.github.com/en/actions)

------------------------------------------------------------------------

**Принцип проекта:** один репозиторий, одна основная ветка `main`,
Markdown-документация в `docs/`, самостоятельные проекты в `projects/`,
лабораторные работы в `labs/`. У каждого проекта --- свои инструменты и
зависимости. Публикация книги не должна запускать и выполнять учебный
код.
