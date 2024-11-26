Создайте новый файл с именем `Dockerfile` в корневом каталоге вашего проекта. Убедитесь, что файл не имеет расширения.
Вот пример Dockerfile, который использует Alpine Linux, Python 3.12, устанавливает зависимости, включая библиотеку Pillow, и загружает файл в контейнер: 

```Dockerfile
# Используем базовый образ Alpine Linux с Python 3.12
FROM python:3.12-alpine

# Устанавливаем зависимости системы
RUN apk add --no-cache \
    build-base \
    python3-dev \
    libjpeg-turbo-dev \
    zlib-dev \
    freetype-dev \
    lcms2-dev \
    openjpeg-dev \
    tiff-dev \
    tk-dev \
    tcl-dev \
    harfbuzz-dev \
    fribidi-dev \
    giflib-dev

# Устанавливаем Python-зависимости
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir pillow

# Создаем рабочую директорию в контейнере
WORKDIR /app

# Копируем ваш файл программы в контейнер
COPY your_program.py /app/

# Указываем команду для запуска программы
CMD ["python", "your_program.py"]
```

### Пояснения:
1. **`FROM python:3.12-alpine`**: Указывает базовый образ с Python 3.12 на основе Alpine Linux.
2. **`apk add`**: Устанавливает системные библиотеки, необходимые для сборки и работы Pillow.
3. **`pip install pillow`**: Устанавливает библиотеку Pillow для Python.
4. **`WORKDIR /app`**: Устанавливает рабочую директорию в контейнере.
5. **`COPY your_program.py /app/`**: Копирует ваш файл программы в рабочую директорию контейнера.
6. **`CMD ["python", "your_program.py"]`**: Указывает команду для запуска программы при старте контейнера.

### Как использовать:
1. Поместите ваш Python файл (например, `your_program.py`) в ту же папку, где находится этот `Dockerfile`.
2. Соберите Docker-образ:  
   ```bash
   docker build -t my-python-app .
   ```
3. Запустите контейнер:  
   ```bash
   docker run --rm my-python-app
   ``` 

Если нужно загрузить другие зависимости в `requirements.txt`, можно заменить часть с `pip install` на:
```Dockerfile
COPY requirements.txt /app/
RUN pip install --no-cache-dir -r requirements.txt
```

Файлы в контейнер будут копироваться из каталога на хосте, где находится **Dockerfile**, если явно не указан другой путь в команде `COPY`.

### Пример:
Если структура вашего проекта такая:
```
project/
├── Dockerfile
├── your_program.py
└── requirements.txt
```

И вы используете команду в Dockerfile:
```dockerfile
COPY your_program.py /app/
```

То файл **`your_program.py`** будет копирован в контейнер из папки **`project/`**, где расположен **Dockerfile**.

---

### Изменение рабочего каталога на хосте
Если вы хотите копировать файлы из другого каталога, можете указать путь относительно **Dockerfile** или абсолютный путь:
```dockerfile
COPY ./src/your_program.py /app/
```

В этом случае файлы копируются из подкаталога `src` внутри папки проекта.

---

### Команды для проверки:
1. **Убедиться, что вы в нужной папке перед сборкой образа**:
   ```bash
   cd /path/to/project
   docker build -t my-python-app .
   ```

2. Если используете другой каталог, указанный в `COPY`, убедитесь, что файл существует. Если файла нет, сборка завершится ошибкой.