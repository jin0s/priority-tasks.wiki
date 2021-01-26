## Endpoints
### Auth
`POST auth/signup`

`POST /auth/login`

`POST /auth/signup`

`POST /auth/logout`

`POST /auth/refresh`

### Tasks
`GET /tasks/all` 
- Not sure about the all yet

`GET /tasks`
- Returns tasks for today

`GET /tasks/{{taskId}}`
- Returns specific task

`POST /tasks`

`PUT /tasks/{{taskId}`

`DELETE /tasks/{{taskId}`

Response of a `GET /tasks`
```
{
  "data": [
    {
      "taskId": "5873f8e5-0f44-4024-b547-4acd444c98ce",
      "userId": "e5eaa83c-f9f2-41e2-9132-8966b1fed584",
      "title": "Update something else",
      "userWeight": "0.50",
      "computedWeight": "0.60",
      "isDeferred": false,
      "repeatFloor": 2,
      "repeatCeiling": 2,
      "lastCompletedDt": "2021-01-01T00:00:00.001Z",
      "lastDeferredDt": "2021-01-01T00:00:00.001Z",
      "createdAt": "2021-01-19T02:51:22.877Z",
      "updatedAt": "2021-01-19T02:51:22.877Z",
      "deletedAt": null
    }
  ],
  "message": "findAll"
}
```



