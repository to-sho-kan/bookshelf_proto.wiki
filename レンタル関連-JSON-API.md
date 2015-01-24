ユーザが関連している書籍一覧(仮)
==========================

Request
-------

* user_id: ユーザID

```
GET /users/:user_id/books
GET /users/:user_id/books?status=all
GET /users/:user_id/books?status=returned
GET /users/:user_id/books?status=checkout
```

### Parameters:
* `status` (optional) - 本の状態 (`all` or `returned` or `checkout`) 未指定時 -> `all`

Response
--------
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
        "returnDate": null,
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

ユーザが 借りている/返した 書籍
==========================

Request
-------

* user_id: ユーザID
* book_id: 書籍ID

```
GET /users/:user_id/books/:books_id
```

Response
--------

```json
{
  "id": 123,
  "title": "Book Title",
  "author": "someone",
  "publisher": "somepublisher",
  "rentals": [
    {
      "checkoutDate": "2015-01-01",
      "returnDate": "2015-01-07",
    },
    {
      "checkoutDate": "2015-02-01",
      "returnDate": null,
    }

  ]
}
```