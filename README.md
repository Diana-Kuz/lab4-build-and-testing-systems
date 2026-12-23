# math_utils

Учебный пакет для вычисления среднего арифметического и дисперсии.

---

## Описание

Пакет math_utils содержит функции:
- mean(values) — среднее арифметическое;
- variance(values) — дисперсия.

---

## Создание и активация виртуального окружения

### - Windows (Git Bash):
    python -m venv .venv
    # Активировать
    source .venv/Scripts/activate

### - Windows (PowerShell):
    python -m venv .venv
    # Активировать:
    .venv\Scripts\Activate.ps1
    # (если ExecutionPolicy мешает — используйте cmd:
    .venv\Scripts\activate.bat)

### - Linux / macOS:
    python3 -m venv .venv
    # Активировать:
    source .venv/bin/activate
    # После активации pip будет из виртуального окружения
    python -V # убедиться, что используется правильный Python

---

## Установка зависимостей
    pip install -r requirements.txt

## Запуск тестов
    pytest -q

## Сборка пакета
    python -m build
