# GREEN API Test Page

Тестовое задание на должность **DevOps разработчик**.  
Проект демонстрирует работу с методами [GREEN-API](https://green-api.com) через простую HTML-страницу.

---

## Особенности

- Подключение к своему инстансу GREEN-API через `idInstance` и `ApiTokenInstance`.
- Поддержка методов:
  - `getSettings` – получение настроек инстанса
  - `getStateInstance` – состояние инстанса
  - `sendMessage` – отправка текстового сообщения
  - `sendFileByUrl` – отправка файла по ссылке
- Результаты отображаются в отдельном поле на странице (только для чтения).
- Удобный макет с панелью управления и выводом ответа API.

---

## Скриншоты

![Screenshot](screenshots/demo.png)

---

## Как использовать

1. Клонируйте репозиторий:

```bash
git clone git@github.com:Parsifal111/green-api-test.git
cd green-api-test
