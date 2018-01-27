# TODO API

## HTTP 응답코드 해석법

- HTTP 2xx : 정상적인 요청의 정상적인 응답이 반환됨
- HTTP 4xx : 클라이언트의 요청이 잘못됨
- HTTP 5xx : 서버에서의 처리가 잘못됨(클라이언트는 아무 잘못 X)

## API Reference

base URL : http://habitapidjango-env.ap-northeast-2.elasticbeanstalk.com

### POST /todos/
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
    "user": "sampleid",
    "todos": [
        {
            "id": "1ddc3d5d-7068-4c61-9594-da0c5d8f86e8",
            "title": "SAMPLE TODO",
            "date": "2018-01-01",
            "done": false
        },
        {
            "id": "7bb5c891-71e0-4cdc-931d-fa8e53e88343",
            "title": "SAMPLE TODO",
            "date": "2018-01-02",
            "done": false
        },
        {
            "id": "a5da51e7-0b63-4ffb-8781-c65c801630b7",
            "title": "SAMPLE TODO",
            "date": "2018-01-03",
            "done": false
        },
    ]
}
```

### POST /todos/create/
해당 user 의 해당 todo 를 생성함. 종료 날짜 까지 생성하며, 없을 시 하루만 생성

- Request body
```json
{
    "user": "user-token",
    "todo": "todo-title",
    "order": 3,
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
    "user": "sampleid",
    "created": [
        {
            "id": "33fe2171-d785-43a6-8e4e-458f6a557dc9",
            "title": "배틀그라운드 10킬하기",
            "date": "2018-01-28",
            "done": false
        },
        {
            "id": "4566f173-1e07-492b-993e-566eaacf18f7",
            "title": "배틀그라운드 10킬하기",
            "date": "2018-01-29",
            "done": false
        },
        {
            "id": "aadecf23-d0e0-4fba-a532-e1bdc2664eb6",
            "title": "배틀그라운드 10킬하기",
            "date": "2018-01-30",
            "done": false
        },
    ]
}
```

### POST /todos/update/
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

### POST /todos/delete/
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