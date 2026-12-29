# Study Computer Science

**[Читать конспекты на сайте](https://skv-analyst.github.io/study-computer-science/)**

Личный учебный репозиторий, посвящённый изучению компьютеров, компьютерных наук и связанных с ними технологий.

Здесь собраны конспекты, практические задания, эксперименты и самостоятельные проекты, которые я создаю в процессе обучения.

**Цель проекта** — сформировать системное понимание того, как работают компьютеры, от физических принципов и цифровой логики
до операционных систем, сетей и прикладного программного обеспечения.

## Структура репозитория

```text
study-computer-science/
├── docs/                 # Конспекты, учебные материалы и иллюстрации
├── projects/             # Самостоятельные проекты и исходный код
├── labs/                 # Лабораторные работы и эксперименты
├── scripts/              # Вспомогательные скрипты
├── .github/workflows/    # Автоматизация сборки и публикации
├── zensical.toml         # Конфигурация документации
├── pyproject.toml        # Зависимости проекта
├── uv.lock               # Зафиксированные версии зависимостей
└── README.md             # Описание репозитория
```

## Документация

Учебные материалы хранятся в формате Markdown и собираются в статический сайт с помощью [Zensical](https://zensical.org/). Для управления зависимостями используется [uv](https://docs.astral.sh/uv/).

### Локальный запуск

1. Клонировать репозиторий.

   ```bash
   git clone https://github.com/skv-analyst/study-computer-science.git
   cd study-computer-science
   ```

2. Установить зависимости.

   ```bash
   uv sync --locked
   ```

3. Запустить локальный сервер.

   ```bash
   uv run zensical serve
   ```

4. Открыть [http://localhost:8000](http://localhost:8000).

### Публикация

При каждом push в ветку `main` GitHub Actions автоматически собирает документацию и публикует её на GitHub Pages. Конфигурация находится в [deploy-docs.yml](.github/workflows/deploy-docs.yml).

## Полезные ссылки

- [Zensical — документация](https://zensical.org/docs/)
- [Zensical — оформление материалов](https://zensical.org/docs/authoring/)
- [Zensical — форматирование текста](https://zensical.org/docs/authoring/formatting/)
- [uv — документация](https://docs.astral.sh/uv/)
- [GitHub Pages — документация](https://docs.github.com/en/pages)
