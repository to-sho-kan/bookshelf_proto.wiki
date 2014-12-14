書籍一覧画面表示に使う予定

## Request
```
GET /books
```

## Response
```json
[
  {
    "id": 123,
    "title": "book_title",
    "author": "someone"
  },
  {
    "id": 124,
    "title": "hogehoge",
    "author": "whooooo?"
  }
]
```

|フィールド名|内容         |
|----------|------------|
|id        |id、必須     |
|title     |タイトル、必須|
|author    |著者、必須    |