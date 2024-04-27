
# `Quad Cipher` - API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/seesion
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Email or username is required",
        "Password is required"
      ]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "token": ""
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that email already exists"
      ]
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that username already exists"
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Invalid email",
        "Username is required",
        "First Name is required",
        "Last Name is required"
      ]
    }
    ```

## Game Rule

### Get a Random Number and add a new game to the database

Return 4 digits of a random number

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/games/random-number
  * Body: 
    ```json
    {
      "max": 7
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 7,
      "difficulty": 7,
      "number": 4721,
      "createdAt": "2024-05-19 20:39:36",
    }
    ```

### Check the input and add the result to the guess database

Return result and number of attempts, if the guess matches the game number, will add time to guess.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/games/result
  * Body: 
   ```json
    {
       "1": 3,
       "2": 6,
       "3": 1,
       "4": 0
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
       ```json
    {
          "id": 1,
          "gameId": 1,
          "number": 5612,
          "location": 4,
          "digit": 4,
          "round": 7,
          "time": 600,
    }
    ```

### Get guess history for the current game

Return all the guesses for the current game

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/history
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Guesses": 
        {
          "id": 1,
          "gameId": 1,
          "number": 5612,
          "location": 1,
          "digit": 1,
          "round": 10,
          "time": null,
       },
       {
          "id": 2,
          "gameId": 1,
          "number": 0628,
          "location": 1,
          "digit": 2,
          "round": 9,
          "time": null,
    }
    }
    ```

### Get a hint

Get a hint for number and location

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/games/hint
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
          "number": 2,
          "position": 1,
    }
    ```

### Get a sum score from multiple games

Get a score by adding up from multiple games

* Require Authentication: true
* Require proper authorization: scores must belong to the current user
* Request
  * Method: GET
  * URL: /api/games/total-score 
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "username": 1500
    }
    ```


### Get all scores from multiple players

Get all scores with descending order

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/all-scores
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Scores": [
        {
          "id": 1,
          "username": "user 1",
          "score": 1200,
          "userId": 1,
        },
        {
          "id": 2,
          "username": "user 2",
          "score": 1100,
          "userId": 2,
        },
        {
          "id": 3,
          "username": "user 3",
          "score": 800,
          "userId": 3,
        },
      ]
    }
    ```

### Get all games

Return all games with associated current user

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/games/all-game
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      [
         {
             "id": 6,
             "userId": 7,
             "number": "4207",
             "difficulty": 1
         },
         {
             "id": 7,
             "userId": 7,
             "number": "5516",
             "difficulty": 1
         },
      [
    }
    ```

### Get fast time for leaderboard

Return the shortest guess time.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/fast-time
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      [
         {
             "time": 600,
             "location": 4,
             "digit": 4,
             "Player": "johnnysmith",
             "id": 1
         },
         {
             "time": 600,
             "location": 4,
             "digit": 4,
             "Player": "johnnysmith",
             "id": 2
         }
      ]
    }
    ```

### Get fast round for leaderboard

Return the fastest guess round.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/games/less-round
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      [
         {
            "gameId": 45,
            "round": 9,
            "time": null,
            "player": "johnnysmith",
            "id": 1
         },
         {
            "gameId": 52,
            "round": 9,
            "time": null,
            "player": "johnnysmith",
            "id": 4
         },
         {
            "gameId": 56,
            "round": 5,
            "time": null,
            "player": "johnnysmith",
            "id": 10
         }
       ]
    }
    ```

### Get Guess History from gameId

Return the guess history from one game

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/gameId/guess
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      [
         {
             "gameId": 33,
             "number": "5403",
             "location": 0,
             "digit": 2,
             "round": 1,
             "time": null
         },
         {
             "gameId": 33,
             "number": "5403",
             "location": 0,
             "digit": 2,
             "round": 2,
             "time": null
         },

      ]
    }
    ```

### Update Current Game when Win

Return the current game with solved

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/win
  * Body: 
    ```json
    {
          "id": 3,
          "solve": true,
    }
    ```
           

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
         {
             "id": 6,
             "userId": 7,
             "number": "4207",
             "difficulty": 1,
            "solve": ture
         },
    }
    ```


### Update Current Game when Win

Return the current game with solved

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/games/win
  * Body: 
    ```json
    {
          "id": 51,
          "time": 560,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      [
         {
             "gameId": 33,
             "number": "5403",
             "location": 0,
             "digit": 2,
             "round": 1,
             "time": 560
         },
    }
    ```