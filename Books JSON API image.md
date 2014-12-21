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
    "author": "someone",
    "publisher": "someone",
    "issue_date": "2015-01-01",
    "status": "1"
  },
  {
    "id": 124,
    "title": "hogehoge",
    "author": "whooooo?",
    "publisher": "someone",
    "issue_date": "2000-12-31",
    "status": "2"
  }
]
```

|フィールド名|内容         |
|----------|------------|
|id        |id、必須     |
|title     |タイトル、必須|
|author    |著者、必須    |
|publisher |出版社、必須|
|issue_date|発行年月日、必須|
|status    |状態、必須|
