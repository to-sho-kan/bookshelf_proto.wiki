# ユーザが関連している書籍一覧(仮)

## Request

* user_id: ユーザID

```
GET /users/:user_id/books
```

## Response
```json
[
  {
    "id": 123,
    "title": "Book Title",
    "author": "someone",
    "publisher": "somepublisher",
    "rentals": [
      {
        "checkoutDate": "2015-01-01",
        "returnDate": "",
      }
    ]
  },
  {
    "id": 456,
    "title": "Book Shelf",
    "author": "Mr.X",
    "publisher": "Pragmatic X",
    "rentals": [
      {
        "checkoutDate": "2014-12-24",
        "returnDate": "2014-12-25",
      }
    ]
  }
]
```
