# User APIs

## 1. User SignUp
To add a new user. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/users/signup
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
   "name":"prasanna",
   "email":"prasanna",
   "username":"prasanna",
   "password":"prasanna"
}
```
#### Sample Response
```sh
{
   "success":true,
   "token":"token",
   "user":{
      "id":"5a26467613c4ad63bfbc9880",
      "name":"prasanna",
      "username":"prasanna",
      "email":"prasanna",
      "followers":[],
      "following":[]
   }
}

```

#### Status Codes:
- 200 Success
- 400 Bad Request
## 2. User Login
To allow registered user to login. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/users/login
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "username": "prasanna",
    "password": "prasanna"
}
```
#### Sample Response
```sh
{
   "success":true,
   "token":"JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7Il9pZCI6IjVhMjY0Njc2MTNjNGFkNjNiZmJjOTg4MCIsIm5hbWUiOiJwcmFzYW5uYSIsImVtYWlsIjoicHJhc2FubmEiLCJ1c2VybmFtZSI6InByYXNhbm5hIiwicGFzc3dvcmQiOiIkMmEkMTAkQWxNRWI0UXRjV2F0VWwxbVpXYkM2ZW9yU0JsZGJuS0plM3FXblZJWGp6a0ZVVHFQT3JHcWkiLCJfX3YiOjAsImNyZWF0ZWRfYXQiOiIyMDE3LTEyLTA1VDA3OjEwOjQ2LjkzNloiLCJ0b3BpY3MiOlsiNWExYjI2NTNmYzJiOWMzMmMzN2QxM2VhIiwiNWExYjI2NjJmYzJiOWMzMmMzN2QxM2VjIiwiNWExYjI3MWNmYzJiOWMzMmMzN2QxM2VkIl0sImZvbGxvd2VycyI6W10sImZvbGxvd2luZyI6W119LCJpYXQiOjE1MTI0NTgyMzR9.i9La45uq4cmWaaPrX8hvpxVYPRMLnAgFZNwYWVkeHaY",
   "user":{
      "id":"5a26467613c4ad63bfbc9880",
      "name":"prasanna",
      "username":"prasanna",
      "email":"prasanna"
   }
}
```

#### Status Code
- 200 Success
- 400 Bad Request
- 403 Forbidden
- 500 Internal Server Error

# Question APIs

## 1. Get Questions
To get a list of all questions. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/getAll
```
#### Request Type
```sh
GET
```

#### Sample Response
```sh
{
    "success": true,
    "body": [
        {
            "_id": "5a1cb4b38b9b2103f6cce1aa",
            "updated_on": "2017-11-28T00:58:27.059Z",
            "question": "what is your name?",
            "is_anonymous": true,
            "user": {
                "_id": "5a1cb3ef8b9b2103f6cce1a9",
                "name": "sreeja_new",
                "email": "sreeja_new@gmail.com",
                "username": "sreeja_new",
                "password": "$2a$10$6N.Jfr9TOXnYsQnsXyROj.bwJ2C51f4yopayH5oCFHbe0KODrWQui",
                "__v": 0,
                "created_at": "2017-11-28T00:55:11.804Z",
                "topics": [],
                "followers": [],
                "following": []
            },
            "__v": 6,
            "created_on": "2017-11-28T00:58:27.059Z",
            "comments": [
                {
                    "_id": "5a1cb5568b9b2103f6cce1ad",
                    "doc_id": "5a1cb4b38b9b2103f6cce1aa",
                    "doc": "question",
                    "comment": "do i have to give full name?",
                    "__v": 0,
                    "created_on": "2017-11-28T01:01:10.509Z"
                },
                {
                    "_id": "5a1cdc8111b744004133f6ff",
                    "doc_id": "5a1cb4b38b9b2103f6cce1aa",
                    "doc": "question",
                    "comment": "do i have to give full name?",
                    "__v": 0,
                    "created_on": "2017-11-28T03:48:17.429Z"
                },
                {
                    "_id": "5a1cdd413ff6ce005656eae1",
                    "doc_id": "5a1cb4b38b9b2103f6cce1aa",
                    "doc": "question",
                    "comment": "do i have to give full name?",
                    "__v": 0,
                    "created_on": "2017-11-28T03:51:29.658Z"
                }
            ],
            "answers": [
                {
                    "_id": "5a1cb7808b9b2103f6cce1ae",
                    "updated_on": "2017-11-28T01:10:24.210Z",
                    "is_anonymous": true,
                    "answer": "This is Sreeja Kannagundla",
                    "user": null,
                    "__v": 0,
                    "created_on": "2017-11-28T01:10:24.207Z",
                    "comments": []
                }
            ],
            "topics": [],
            "followers": [
                {
                    "_id": "5a1cb3ef8b9b2103f6cce1a9",
                    "name": "sreeja_new",
                    "email": "sreeja_new@gmail.com",
                    "username": "sreeja_new",
                    "password": "$2a$10$6N.Jfr9TOXnYsQnsXyROj.bwJ2C51f4yopayH5oCFHbe0KODrWQui",
                    "__v": 0,
                    "created_at": "2017-11-28T00:55:11.804Z",
                    "topics": [],
                    "followers": [],
                    "following": []
                }
            ],
            "is_answered": false
        },
        {
            "_id": "5a1e3827d0555201522ac868",
            "updated_on": "2017-11-29T04:31:35.967Z",
            "question": "Where is moon?",
            "is_anonymous": false,
            "user": {
                "_id": "5a1e37fdd0555201522ac867",
                "name": "divya",
                "email": "divya",
                "username": "divya",
                "password": "$2a$10$1x7nbdBks2i.QnRS5gkBhuJ4.rt6WyGBm018cpXLBZdtNKYGCwD3y",
                "__v": 0,
                "created_at": "2017-11-29T04:30:53.381Z",
                "topics": [],
                "followers": [],
                "following": []
            },
            "__v": 0,
            "created_on": "2017-11-29T04:31:35.967Z",
            "comments": [],
            "answers": [],
            "topics": [],
            "followers": [
                {
                    "_id": "5a1e37fdd0555201522ac867",
                    "name": "divya",
                    "email": "divya",
                    "username": "divya",
                    "password": "$2a$10$1x7nbdBks2i.QnRS5gkBhuJ4.rt6WyGBm018cpXLBZdtNKYGCwD3y",
                    "__v": 0,
                    "created_at": "2017-11-29T04:30:53.381Z",
                    "topics": [],
                    "followers": [],
                    "following": []
                }
            ],
            "is_answered": false
        }
    ],
    "msg": "Successfully retrieved all questions."
}
```
#### Status Codes:
- 200 - Success
- 500 - Internal Server Error


## 2. Post New Question
To post a new question . The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/ask/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "user_id" : "quorauser",
  "is_anonymous" : true,
  "name" : "When did the great war start ?"
}
```

#### Sample Response
```sh
{
    "success": true,
    "body": {
        "id": "5a03d857ba9a7a01f2b69c8d",
        "question": "When did the great war start?",
        "user_id": "12",
        "created_on": "2017-11-09T04:23:51.301Z",
        "updated_on": "2017-11-09T04:23:51.301Z"
    },
    "msg": "Successfully saved question to db"
}
```

#### Status Code
- 200 - Success
- 500 - Internal server Error

## 3. Edit a Question
To edit/modify an existing question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/edit/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "user_id" : "XYZ",
  "is_anonymous" : "true", //or false
  "name" : "When did the great war of the seven kingdoms start ?"
}
```
#### Sample Response
```sh
{
    "success": true,
    "msg": "Updated Successfully"
}
```
#### Status Code
- 200 Success
- 400 Bad Request
- 403 Forbidden
- 500 Internal Server Error

## 4. Unanswered Questions
Gets the list of unanswered questions. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/getUnanswered
```
#### Request Type
```sh
GET
```

#### Sample Response
```sh
{
	"success": true,
	"body": [{
			"_id": "5a26076564d7ca2e76f16d8f",
			"updated_on": "2017-12-05T02:41:41.810Z",
			"question": "sgdfgsdrgsdf",
			"is_anonymous": false,
			"user": {
				"_id": "5a24ba9c79bdbf1d2e7b4956",
				"name": "Surya Prasanna",
				"email": "s",
				"username": "s",
				"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
				"__v": 0,
				"created_at": "2017-12-04T03:01:48.536Z",
				"topics": [],
				"followers": [],
				"following": []
			},
			"__v": 0,
			"created_on": "2017-12-05T02:41:41.810Z",
			"comments": [],
			"answers": [],
			"topics": [],
			"followers": [{
				"_id": "5a24ba9c79bdbf1d2e7b4956",
				"name": "Surya Prasanna",
				"email": "s",
				"username": "s",
				"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
				"__v": 0,
				"created_at": "2017-12-04T03:01:48.536Z",
				"topics": [],
				"followers": [],
				"following": []
			}],
			"is_answered": false
		},
		{
			"_id": "5a26078764d7ca2e76f16d91",
			"updated_on": "2017-12-05T02:42:15.157Z",
			"question": "sdsdsdsd",
			"is_anonymous": false,
			"user": {
				"_id": "5a24ba9c79bdbf1d2e7b4956",
				"name": "Surya Prasanna",
				"email": "s",
				"username": "s",
				"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
				"__v": 0,
				"created_at": "2017-12-04T03:01:48.536Z",
				"topics": [],
				"followers": [],
				"following": []
			},
			"__v": 5,
			"created_on": "2017-12-05T02:42:15.157Z",
			"comments": [
				"5a261ee9f23b3445f19def1e",
				"5a261f9cf23b3445f19def1f",
				"5a261febf23b3445f19def20",
				"5a262017f23b3445f19def21",
				"5a262145a55ebc471b5a0489"
			],
			"answers": [],
			"topics": [],
			"followers": [{
				"_id": "5a24ba9c79bdbf1d2e7b4956",
				"name": "Surya Prasanna",
				"email": "s",
				"username": "s",
				"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
				"__v": 0,
				"created_at": "2017-12-04T03:01:48.536Z",
				"topics": [],
				"followers": [],
				"following": []
			}],
			"is_answered": false
		}
	],
	"msg": "Successfully retrieved unanswered questions."
}
```
#### Status Code
- 200 Success
- 500 Internal Server Error

## 5. Get Question
This api will get the question information. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/question/get?question_id=QID
```
#### Request Type
```sh
GET
```
#### Sample Request
```sh
http://localhost:3000/question/get?question_id=5a26078764d7ca2e76f16d91
```
#### Sample Response
```sh
{
	"success": true,
	"body": {
		"_id": "5a26078764d7ca2e76f16d91",
		"updated_on": "2017-12-05T02:42:15.157Z",
		"question": "sdsdsdsd",
		"is_anonymous": false,
		"user": {
			"_id": "5a24ba9c79bdbf1d2e7b4956",
			"name": "Surya Prasanna",
			"email": "s",
			"username": "s",
			"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
			"__v": 0,
			"created_at": "2017-12-04T03:01:48.536Z",
			"topics": [],
			"followers": [],
			"following": []
		},
		"__v": 5,
		"created_on": "2017-12-05T02:42:15.157Z",
		"comments": [{
			"_id": "5a262145a55ebc471b5a0489",
			"doc_id": "5a26078764d7ca2e76f16d91",
			"doc": "questions",
			"comment": "Ramayan1",
			"user": {
				"_id": "5a24ba9c79bdbf1d2e7b4956",
				"name": "Surya Prasanna",
				"email": "s",
				"username": "s",
				"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
				"__v": 0,
				"created_at": "2017-12-04T03:01:48.536Z",
				"topics": [],
				"followers": [],
				"following": []
			},
			"__v": 0,
			"created_on": "2017-12-05T04:32:05.585Z"
		}],
		"answers": [],
		"topics": [],
		"followers": [{
			"_id": "5a24ba9c79bdbf1d2e7b4956",
			"name": "Surya Prasanna",
			"email": "s",
			"username": "s",
			"password": "$2a$10$e.SuNE8eMCt9XibF798WpupWe2xQYKHtQvIT0hC9WDCk2IG5z/RB.",
			"__v": 0,
			"created_at": "2017-12-04T03:01:48.536Z",
			"topics": [],
			"followers": [],
			"following": []
		}],
		"is_answered": false
	},
	"msg": "Successfully retrieved question."
}
```
#### Status Code
- 200 Success
- 500 Internal Server Error

# Answer APIs

## 1. Answer a Question
To post an answer to a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/answer/put/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "XYZ",
    "is_anonymous" : "true", //or false
    "name" : "Great war started in 1914 and lasted for 3 years!",
    "question_id" : "5a03d857ba9a7a01f2b69c8d"
}
```

#### Sample Response
```sh
{
    "success": true,
    "body": {
        "id": "5a03e9d1ba9a7a01f2b69c95",
        "answer": "Great war started in 1914 and lasted for 3 years!",
        "user_id": "XYZ",
        "created_on": "2017-11-09T05:38:25.254Z",
        "updated_on": "2017-11-09T05:38:25.254Z"
    },
    "msg": "Successfully saved answer to db"
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 2. Edit an Answer
To edit/modify an existing answer posted you. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/answer/edit/
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
  "id" : "5a03e9d1ba9a7a01f2b69c95",
  "name" : "Great war started in 1914 and lasted for 3 years!",
  "user_id" : "XYZ"
}
```
#### Sample Response
```sh
{
    "success": true,
    "msg": "Updated Succesfully"
}
```
#### Status Codes
- 200 Success
- 403 Forbidden
- 500 Internal Server Error

# Follow/Unfollow APIs

## 1. Follow Question
To follow a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/follow/question
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1b2b163a7a8835d2343b88",
    "question_id" : "5a1b4d3d09d1ab4ec671b9d3"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```

#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 2. Follow Topic
To follow a topic. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/follow/topic
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1b2ef599e41137eb531553",
    "topic_id" : "5a1b271cfc2b9c32c37d13ed"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 3. Follow User
To follow a user. The request and response for this API are as follows:
### URL
#### URL
```sh
http://localhost:3000/follow/user
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "follow_user_id" : "5a1b2b163a7a8835d2343b88",
    "user_id" : "5a1b2ef599e41137eb531553"
}
```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 4. Unfollow Question
To unfollow a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/unfollow/question
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1b2ef599e41137eb531553",
    "unfollow_question_id" : "5a1b4d3d09d1ab4ec671b9d3"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 5. Unfollow Topic
To unfollow a topic. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/unfollow/topic
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1b2ef599e41137eb531553",
    "unfollow_topic_id" : "5a1b271cfc2b9c32c37d13ed"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 6. Unfollow User
To unfollow a user. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/unfollow/user
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1b2b163a7a8835d2343b88",
    "unfollow_user_id" : "5a1b2ef599e41137eb531553"
}

```
#### Sample Response
```sh
{
    "success": true,
    "body":{
        “_id": "5a1b2b163a7a8835d2343b88",
        "name": "surya",
        "email": "surya",
        "username": "surya",
        "password": "$2a$10$QEJJsKjyCXFalnJFsv1aE.waTCfm9Qg92LOt0FpkrE1HEnXB/UCzi",
        "__v": 0,
        "created_at": "2017-11-26T20:59:02.207Z",
        "topics":[
            {"_id": "5a1b265cfc2b9c32c37d13eb", "topic": "Greek Mythology", "__v": 1, …},
            {"_id": "5a1b2725fc2b9c32c37d13ee", "topic": "DC Comics", "__v": 0, …},
            {"_id": "5a1b271cfc2b9c32c37d13ed", "topic": "History", "__v": 27, …}
        ],
        "followers":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ],
        "following":[
            {"_id": "5a1b2ef599e41137eb531553", "name": "prasanna", "email": "prasanna", "username": "prasanna",…}
        ]
    },
    "msg": "Successfully followed the question."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

# Comments APIs

## 1. Comment on question
To comment on a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/comment/question
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1cb3ef8b9b2103f6cce1a9",
    "question_id": "5a1cb4b38b9b2103f6cce1aa",
    "comment" : "do i have to give full name?"
}
```

#### Sample Response
```sh
{
    "success": true,
    "body": {
        "__v": 0,
        "doc_id": "5a1cb4b38b9b2103f6cce1aa",
        "doc": "question",
        "comment": "do i have to give full name?",
        "_id": "5a1cdd413ff6ce005656eae1",
        "created_on": "2017-11-28T03:51:29.658Z"
    },
    "msg": "successfully posted comment for question"
 }
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 2. Comment on answer
To comment on an answer to a question. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/comment/answer
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "user_id" : "5a1cb3ef8b9b2103f6cce1a9",
    "question_id": "5a1cb4b38b9b2103f6cce1aa",
    "answer_id": "5a1cb7ce8b9b2103f6cce1af",
    "comment" : "This is a really good answer."
}
```
#### Sample Response
```sh
{
    "success": true,
    "body": {
        "__v": 0,
        "doc_id": "5a1cb7ce8b9b2103f6cce1af",
        "doc": "answer",
        "comment": "This is a really good answer.",
        "_id": "5a1cdd413ff6ce005656eae1",
        "created_on": "2017-11-28T03:51:29.658Z"
    },
    "msg": "successfully posted comment for question"
 }
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error


# Topics APIs

## 1. Create a topic
This api let you create a new topic. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/topic/create
```
#### Request Type
```sh
POST
```
#### Sample Request
```sh
{
    "topic" : "History"
}
```
#### Sample Response
```sh
{
	"success": true,
	"body": {
		"__v": 0,
		"topic": "DC Comics",
		"_id": "5a265dfd078dc07b83aae2da",
		"created_on": "2017-12-05T08:51:09.189Z",
		"followers": []
	},
	"msg": "Successfully created topic."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 2. Get a Topic
This api retrieves a single topic from the database. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/topic/get?topic_ic=TOPIC_ID
```
#### Request Type
```sh
GET
```
#### Sample Request
```sh
http://localhost:3000/topic/get?topic_ic=5a265dfd078dc07b83aae2da
```
#### Sample Response
```sh
{
	"success": true,
	"body": {
		"_id": "5a265dfd078dc07b83aae2da",
		"topic": "DC Comics",
		"__v": 0,
		"created_on": "2017-12-05T08:51:09.189Z",
		"followers": []
	},
	"msg": "Successfully retrieved topic."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error

## 3. Get all Topics
This api retrieves all the topics present in the database. The request and response for this API are as follows:
#### URL
```sh
http://localhost:3000/topic/all
```
#### Request Type
```sh
GET
```
#### Sample Request
```sh
http://localhost:3000/topic/all
```
#### Sample Response
```sh
{
	"success": true,
	"body": [{
			"_id": "5a1b2653fc2b9c32c37d13ea",
			"topic": "Marvel",
			"__v": 0,
			"created_on": "2017-11-26T20:38:43.867Z",
			"followers": []
		},
		{
			"_id": "5a1b265cfc2b9c32c37d13eb",
			"topic": "Greek Mythology",
			"__v": 1,
			"created_on": "2017-11-26T20:38:52.950Z",
			"followers": []
		},
		{
			"_id": "5a1b2662fc2b9c32c37d13ec",
			"topic": "Norse Mythology",
			"__v": 0,
			"created_on": "2017-11-26T20:38:58.288Z",
			"followers": []
		},
		{
			"_id": "5a1b271cfc2b9c32c37d13ed",
			"topic": "History",
			"__v": 28,
			"created_on": "2017-11-26T20:42:04.446Z",
			"followers": [{
				"_id": "5a26467613c4ad63bfbc9880",
				"name": "prasanna",
				"email": "prasanna",
				"username": "prasanna",
				"password": "$2a$10$AlMEb4QtcWatUl1mZWbC6eorSBldbnKJe3qWnVIXjzkFUTqPOrGqi",
				"__v": 1,
				"created_at": "2017-12-05T07:10:46.936Z",
				"topics": ["5a1b2653fc2b9c32c37d13ea", "5a1b2662fc2b9c32c37d13ec", "5a1b271cfc2b9c32c37d13ed", "5a1b271cfc2b9c32c37d13ed"],
				"followers": [],
				"following": []
			}]
		},
		{
			"_id": "5a1b2725fc2b9c32c37d13ee",
			"topic": "DC Comics",
			"__v": 0,
			"created_on": "2017-11-26T20:42:13.318Z",
			"followers": []
		}
	],
	"msg": "Successfully retrieved topics."
}
```
#### Status Codes
- 200 Success
- 400 Bad Request
- 500 Internal Server Error
