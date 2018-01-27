# TODO API

## HTTP 응답코드 해석법

- HTTP 2xx : 정상적인 요청의 정상적인 응답이 반환됨
- HTTP 4xx : 클라이언트의 요청이 잘못됨
- HTTP 5xx : 서버에서의 처리가 잘못됨(클라이언트는 아무 잘못 X)

## API Reference

base URL : http://habitapidjango-env.ap-northeast-2.elasticbeanstalk.com

### POST /todos
해당 user 의 모든 todo(해당 달에 한함) 을 리턴함. 미래의 todo 는 리턴하지 않음!

- Request body
```json
{
  "user": "user-token",
  "month": 5
}
```

- Response: HTTP 200 OK
```json
{
  "user": "user-token",
  "todos": [
    {
      "title": "팔굽혀펴기 20개 하기",
      "done": true
    },
    {
      "title": "배틀그라운드 치킨먹기",
      "done": false
    }
  ]
}
```

### POST /todos/create
해당 user 의 해당 todo 를 생성함. 종료 날짜 까지 생성하며, 없을 시 하루만 생성

- Request body
```json
{
  "user": "user-token",
  "todo": "todo-title",
  "until": {
    "year": 2018,
    "month": 2,
    "day": 7
  }
}
```

- Response: HTTP 201 Created
```json
{
  "user": "user-token",
  "created": {
    "title": "todo-title",
    "date": "today",
    "done": false
  }
}
```

### POST /todos/update
해당 user 의 해당 todo 의 내용을 변경함

- Request body
```json
{
  "user": "user-token",
  "todo": "todo-title",
  "update": {
    "done": true
  }
}
```
Update 에 들어가는 정보는 `title`, `done` 중 하나! 

- Response: HTTP 200 OK
```json
{
  "user": "user-token",
  "todo": "todo-title",
  "updated": {
    "done": true
  }
}
```

### POST /todos/delete
해당 user 의 해당 todo 를 삭제함

- Request body
```json
{
  "user": "user-token",
  "todo": "todo-title"
}
```

- Response: HTTP 200 OK
```json
{
  "user": "user-token",
  "deleted": {
    "title": "todo-title",
    "date": "today",
    "done": false
  }
}
```