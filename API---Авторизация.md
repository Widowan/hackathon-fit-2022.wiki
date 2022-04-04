## `GET /api/signUp`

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
