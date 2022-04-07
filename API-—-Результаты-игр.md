## `GET /api/getAllGameResultsByUser`

Описание: Возвращает **все** игры пользователя

Параметры:
* token : String : Токен

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "gameResults": [
      {
        "id": 3,
        "userId": 1,
        "gameId": 1,
        "result": true,
        "score": 300,
        "timeElapsed": 34.245,
        "dateTimestamp": 1649355464
      },
      {
        "id": 4,
        "userId": 1,
        "gameId": 1,
        "result": true,
        "score": 200,
        "timeElapsed": 12.2485,
        "dateTimestamp": 1649355831
      }
    ]
  }
  ```
  Примечание: список может быть пустым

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
  Причина: Не удалось подключиться в базе данных  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Couldn't access the database"
  }
  ```
---
## `GET /api/getGameResultsByUser`

Описание: Возвращает **все** игры пользователя

Параметры:
* token : String : Токен
* gameId : Integer : Идентификатор игры

Примечение: Описание возвращаемых параметров см. далее

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "gameResults": [
      {
        "id": 3,
        "userId": 1,
        "gameId": 1,
        "result": true,
        "score": 300,
        "timeElapsed": 34.245,
        "dateTimestamp": 1649355464
      },
      {
        "id": 4,
        "userId": 1,
        "gameId": 1,
        "result": true,
        "score": 200,
        "timeElapsed": 12.2485,
        "dateTimestamp": 1649355831
      }
    ]
  }
  ```
  Примечание: список может быть пустым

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
  Причина: Не удалось подключиться в базе данных  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Couldn't access the database"
  }
  ```
---
## `POST /api/addGameResult`

Описание: Создает запись о результатах игры

Параметры:
* token : String : Токен
* gameId : Integer : Индентификатор игры
* result : Boolean : Результат игры, если применимо (true - победа, false - поражение), иначе - null
* score : Integer : Набранное количество очков
* timeElapsed : Float : Длительность игры

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "gameResult": {
      "id": 29,
      "userId": 1,
      "gameId": 1,
      "result": true,
      "score": 228,
      "timeElapsed": 20.333,
      "dateTimestamp": 1649369888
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

* Статус: 401  
  Причина: Такой игры не существует  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Game doesn't exists"
  }
  ```

* Статус: 500  
  Причина: Не удалось создать запись в базе данных  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Couldn't create database entry"
  }
  ```
---
## `GET /api/getLeaderboard`

Описание: Возвращает таблицу лидеров (топ-10) по игре, включая текущего пользователя (он может быть 11-м)

Параметры:
* token : String : Токен
* gameId : Integer : Идентификатор игры

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "leaderboard": [
      {
        "userId": 1,
        "place": 1,
        "sumScore": 1184,
        "username": "widowan"
      },
      {
        "userId": 4,
        "place": 2,
        "sumScore": 1019,
        "username": "MyUse2222r"
      }
      ...
    ]
  }
  ```
  Примечание: список может быть может содержать меньше 10 элементов (в т.ч. 0), если в БД недостаточно записей

* Статус: 403  
  Причина: Неправильный (недействующий) токен  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Invalid token"
  }
  ```

* Статус: 401  
  Причина: Такой игры не существует  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Game doesn't exists"
  }
  ```

* Статус: 500  
  Причина: Не удалось подключиться в базе данных  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Couldn't access the database"
  }
  ```
---
## `GET /api/getGameTotalResult`

Описание: Возвращает результаты игрока в игре за последние n дней

Параметры:
* token : String : Токен
* gameId : Integer : Идентификатор игры
* days : Integer : Кол-во дней, за которые нужно получить статистику

Ответы:
* Статус: 200  
  Тело:
  ```json
  {
    "ok": true,
    "gameTotalResult": {
      "userId": 1,
      "gameId": 2,
      "sumScore": 4444477
    }
  }
  ```
  Примечание: успешность игры не учитывается (считаются так же и проигранные игры)

* Статус: 403  
  Причина: Неправильный (недействующий) токен  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Invalid token"
  }
  ```

* Статус: 401  
  Причина: Такой игры не существует  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Game doesn't exists"
  }
  ```

* Статус: 401  
  Причина: Не найдено записей об играх за указанный период  
  Тело:
  ```json
  {
    "ok": false,
    "reason": "Nothing found"
  }
  ```