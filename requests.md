Вот готовый текст для GitHub Wiki в формате Markdown:
# Руководство по работе с библиотекой Requests в Python

Библиотека `requests` позволяет отправлять HTTP-запросы из Python. Это удобный инструмент для взаимодействия с веб-сервисами и API.

## Оглавление
1. [Установка](#установка)
2. [Базовые HTTP-запросы](#базовые-http-запросы)
3. [Работа с заголовками](#работа-с-заголовками)
4. [Обработка ошибок](#обработка-ошибок)
5. [Куки](#куки)
6. [Сессии](#сессии)
7. [Загрузка файлов](#загрузка-файлов)
8. [Таймауты](#таймауты)
9. [Прокси](#прокси)
10. [Аутентификация](#аутентификация)
11. [Дополнительные возможности](#дополнительные-возможности)
12. [Советы](#советы)

---

## Установка
```bash
pip install requests

---

## Базовые HTTP-запросы

### GET-запросimport requests

response = requests.get('https://api.github.com')
print(response.status_code)  # Код статуса (200 = OK)
print(response.json())       # Ответ в формате JSON

### GET с параметрамиparams = {'page': 2, 'limit': 10}
response = requests.get('https://httpbin.org/get', params=params)
print(response.url)  # URL с параметрами: https://httpbin.org/get?page=2&limit=10

### POST-запрос# Отправка формы
response = requests.post('https://httpbin.org/post', data={'key': 'value'})

# Отправка JSON
response = requests.post('https://httpbin.org/post', json={'name': 'John'})

### Другие методыrequests.put('https://httpbin.org/put', data={'key': 'value'})
requests.delete('https://httpbin.org/delete')
requests.patch('https://httpbin.org/patch', data={'key': 'value'})

---

## Работа с заголовкамиheaders = {
    'User-Agent': 'MyApp/1.0',
    'Authorization': 'Bearer YOUR_TOKEN'
}

response = requests.get('https://httpbin.org/headers', headers=headers)
print(response.json()['headers'])

---

## Обработка ошибокtry:
    response = requests.get('https://httpbin.org/status/404')
    response.raise_for_status()  # Проверка на ошибки 4xx/5xx
except requests.exceptions.HTTPError as err:
    print(f"Ошибка: {err}")

---

## Куки# Получение кук
response = requests.get('https://httpbin.org/cookies/set/session/12345')
print(response.cookies)  # <RequestsCookieJar>

# Отправка кук
cookies = {'session_id': '67890'}
response = requests.get('https://httpbin.org/cookies', cookies=cookies)

---

## Сессииwith requests.Session() as session:
    # Сохраняет куки и заголовки между запросами
    session.get('https://httpbin.org/cookies/set/session/12345')
    response = session.get('https://httpbin.org/cookies')
    print(response.json())

---

## Загрузка файловwith open('file.txt', 'rb') as f:
    files = {'file': f}
    response = requests.post('https://httpbin.org/post', files=files)

---

## Таймаутыtry:
    response = requests.get('https://httpbin.org/delay/5', timeout=3)
except requests.exceptions.Timeout:
    print("Превышено время ожидания!")

---

## Проксиproxies = {
    'http': 'http://10.10.1.10:3128',
    'https': 'http://10.10.1.10:1080',
}
response = requests.get('https://httpbin.org/ip', proxies=proxies)

---

## Аутентификацияfrom requests.auth import HTTPBasicAuth

response = requests.get(
    'https://httpbin.org/basic-auth/user/passwd',
    auth=('user', 'passwd')  # или HTTPBasicAuth('user', 'passwd')
)

---

## Дополнительные возможности

### Потоковая передачаresponse = requests.get('https://httpbin.org/stream/10', stream=True)
for line in response.iter_lines():
    if line:
        print(line.decode('utf-8'))

### Сжатие данныхheaders = {'Accept-Encoding': 'gzip'}
response = requests.get('https://httpbin.org/gzip', headers=headers)

---

## Советы

✅ Всегда:
- Проверяйте status_code или используйте raise_for_status()
- Указывайте timeout в продакшн-коде
- Используйте сессии для нескольких запросов

❌ Не делайте:
- Не обрабатывайте ответ без проверки статуса
- Не используйте небезопасные прокси
- Не отправляйте чувствительные данные без HTTPS

Официальная документация: [requests.readthedocs.io](https://requests.readthedocs.io/)

Тестовый сервер для экспериментов: [httpbin.org](https://httpbin.org)
``
