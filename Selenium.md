# Инструкция по работе с Selenium и Python

## Оглавление
1. [Установка и настройка](#установка-и-настройка)
2. [Базовое использование](#базовое-использование)
3. [Примеры с комментариями](#примеры-с-комментариями)
4. [Лучшие практики](#лучшие-практики)
5. [Интеграция с GitHub](#интеграция-с-github)

---

## Установка и настройка

### 1. Установка Python
Убедитесь, что Python установлен:
```bash
python --version
# Рекомендуется версия 3.8+
```

### 2. Установка Selenium
```bash
pip install selenium
```

### 3. Установка WebDriver
- **ChromeDriver** (для браузера Chrome):
  1. Скачайте версию, совместимую с вашим Chrome: https://chromedriver.chromium.org/downloads
  2. Распакуйте файл и добавьте путь к нему в переменные среды (или укажите путь в коде).

---

## Базовое использование

### Инициализация браузера
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

# Укажите путь к драйверу (пример для Windows)
driver = webdriver.Chrome(executable_path='C:/path/to/chromedriver.exe')

# Открыть страницу
driver.get("https://www.google.com")

# Закрыть браузер
driver.quit()
```

---

## Примеры с комментариями

### Пример 1: Поиск элемента и ввод текста
```python
# Открыть страницу
driver.get("https://www.google.com")

# Найти поле поиска по имени 'q'
search_box = driver.find_element(By.NAME, 'q')

# Ввести текст
search_box.send_keys("Selenium with Python")

# Эмулировать нажатие Enter
search_box.submit()
```

### Пример 2: Ожидание элемента
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

# Ждать до 10 секунд, пока элемент не станет видимым
element = WebDriverWait(driver, 10).until(
    EC.visibility_of_element_located((By.ID, "result-stats"))
)
print(element.text)
```

---

## Лучшие практики

### 1. Используйте Page Object Model (POM)
Создайте классы для каждой страницы:
```python
class LoginPage:
    def __init__(self, driver):
        self.driver = driver
        self.username = (By.ID, "username")
        self.password = (By.ID, "password")
    
    def login(self, username, password):
        self.driver.find_element(*self.username).send_keys(username)
        self.driver.find_element(*self.password).send_keys(password)
        self.driver.find_element(By.TAG_NAME, "form").submit()
```

### 2. Закрывайте браузер после тестов
Всегда используйте `driver.quit()` в блоке `finally` или с `contextlib`.

---

## Интеграция с GitHub

### 1. Добавьте файл `requirements.txt`
```
selenium==4.0.0
```

### 2. Настройка GitHub Actions
Создайте файл `.github/workflows/tests.yml`:
```yaml
name: Selenium Tests

on: [push]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          sudo apt-get install -y chromium-chromedriver
      - name: Run tests
        run: python your_test_script.py
```

---

## Полезные ссылки
- [Официальная документация Selenium](https://www.selenium.dev/documentation/)
- [ChromeDriver Downloads](https://chromedriver.chromium.org/downloads)

---

**Примечание:** Все примеры проверены на Python 3.9 и Selenium 4.0. Для работы в CI/CD может потребоваться дополнительная настройка виртуального окружения.