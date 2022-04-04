## `GET /api/signUp`

Описание: Регистрация нового пользователя

Параметры:
* username : String : Имя пользователя
* password : String : Пароль пользователя

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "token": "rzUWLcgd5YgMvywjnHB2D8kGQu8YuvuY"
  }
  ```
  Примечание: Длина токена - 32 символа, алфавит - [a-zA-Z0-9]

* Статус: 401  
  Причина: Пользователь уже существует  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "User already exists"
  }
  ```

* Статус: 500  
  Причина: Не удалось создать пользователя  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "Couldn't create user"
  }
  ```
---
## `GET /api/signIn`

Описание: Авторизация

Параметры:
* username : String : Имя пользователя
* password : String : Пароль пользователя

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "token": "rzUWLcgd5YgMvywjnHB2D8kGQu8YuvuY"
  }
  ```
  Примечание: Предыдущие токены аннулируются

* Статус: 401  
  Причина: Пользователь не существует  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "User doesn't exists"
  }
  ```

* Статус: 403  
  Причина: Неправильный пароль  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "Invalid credentials"
  }
  ```
---
## `GET /api/signOut`

Описание: Выход из профиля (аннулирование токена)

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "message": "Success"
  }
  ```
* Статус: 403  
  Причина: Неправильный (недействующий) токен  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "Invalid token"
  }
  ```
* Статус: 500  
  Причина: Не удалось сбросить токен  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "Couldn't expire token"
  }
  ```
---
## `GET /api/getMe`

Описание: Получение информации о профиле по токену

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "me": {
      "id": 4,
      "username": "Widowan"
    }
  }
  ```
* Статус: 403  
  Причина: Неправильный (недействующий) токен  
  Тело:  
  ```json
  {
    "ok": false,
    "reason": "Invalid token"
  }
  ```
---
## `GET /api/usernameIsUnique`

Описание: Проверка уникальности имени пользователя

Параметры:
* username : String : Имя пользователя

Ответы:
* Статус: 200  
  Причина: Имя пользователя уникально  
  Тело:
  ```json
  {
    "ok": true,
    "message": "Username is unique"
  }
  ```
* Статус: 401  
  Причина: Имя пользователя не уникально  
  Тело:  
  ```json
  {
    "ok": false,
    "message": "Username is not unique"
  }
  ```