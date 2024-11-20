Использование GitHub Actions для проверки, рефакторинга и отладки кода на Python включает в себя настройку автоматизированного процесса (CI/CD), который выполняется каждый раз при изменении кода в репозитории. Вот пошаговый алгоритм настройки и выполнения этой задачи:

---

### 1. **Создание рабочей среды (workflow)**

Файл настроек для GitHub Actions создается в директории `.github/workflows`. Например, создайте файл `ci.yml`.

---

### 2. **Установка триггеров для запуска workflow**

Вы можете настроить запуск workflow при событиях, таких как `push`, `pull_request` или `schedule`. Например:

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
```

---

### 3. **Настройка окружения Python**

Добавьте шаг для установки нужной версии Python и зависимостей. Используйте официальный экшн `actions/setup-python`:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
```

---

### 4. **Добавление проверки кода (linting)**

Проверка кода помогает выявить ошибки стиля и простые синтаксические проблемы. Используйте, например, **flake8**:

- Установите `flake8`:
  ```bash
  pip install flake8
  ```

- Включите шаг в workflow:

```yaml
      - name: Run linting
        run: |
          pip install flake8
          flake8 .
```

---

### 5. **Рефакторинг с помощью инструментов форматирования**

Для автоматического форматирования кода используйте **black** или **isort**:

- Установите `black`:
  ```bash
  pip install black
  ```

- Включите шаг в workflow:

```yaml
      - name: Format code
        run: |
          pip install black
          black --check .
```

**Примечание:** Флаг `--check` проверяет, соответствует ли код форматированию, не изменяя его.

---

### 6. **Тестирование**

Для запуска тестов используйте **pytest**:

- Установите `pytest`:
  ```bash
  pip install pytest
  ```

- Добавьте тестовый шаг:

```yaml
      - name: Run tests
        run: |
          pip install pytest
          pytest
```

---

### 7. **Покрытие тестов**

Для оценки покрытия тестов используйте **coverage.py**:

- Установите `coverage` и `pytest-cov`:
  ```bash
  pip install coverage pytest-cov
  ```

- Включите в workflow:

```yaml
      - name: Run tests with coverage
        run: |
          pip install coverage pytest-cov
          pytest --cov=your_project
```

---

### 8. **Отладка**

Для отладки добавьте вывод подробной информации:

- Включите вывод ошибок:
  ```yaml
      - name: Debugging step
        run: echo "Debugging log"
  ```

- Установите детализированные логи:
  ```yaml
      - name: Enable debug mode
        run: |
          export ACTIONS_STEP_DEBUG=true
  ```

---

### Полный пример workflow

```yaml
name: Python CI

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run linting
        run: |
          pip install flake8
          flake8 .

      - name: Format code
        run: |
          pip install black
          black --check .

      - name: Run tests with coverage
        run: |
          pip install coverage pytest-cov
          pytest --cov=your_project

      - name: Debugging step
        run: echo "All steps completed successfully!"
```

---

### Итог

Этот pipeline автоматизирует:
- Проверку стиля кода.
- Форматирование.
- Запуск тестов с отчетами о покрытии.

Теперь, каждый раз при изменении кода, GitHub Actions будет проверять его качество и показывать результаты прямо в репозитории.