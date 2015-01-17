# 書籍一覧

## Request
```
GET /books
```

## Response
```json
[
  {
    "id": 123,
    "title": "book title",
    "author": "someone",
    "publisher": "someone",
    "issueDate": "2015-01-01"
  },
  {
    "id": 124,
    "title": "hogehoge",
    "author": "whooooo?",
    "publisher": "someone",
    "issueDate": "2000-12-31"
  }
]
```

|フィールド名|内容         |
|----------|------------|
|id        |id、必須     |
|title     |タイトル、必須|
|author    |著者、必須    |
|publisher |出版社、必須|
|issueDate|発行日、必須|

# 書籍詳細

## Request
```
GET /books/:book_id
```

## Response
```json
{
  "id": 123,
  "title": "book title",
  "author": "someone",
  "publisher": "someone",
  "issueDate": "2015-01-01"
}
```

|フィールド名|内容         |
|----------|------------|
|id        |id          |
|title     |タイトル     |
|author    |著者         |
|publisher |出版社       |
|issueDate|発行日        |


<!-- # 書籍新規登録 -->
<!-- ## Request -->
<!-- ``` -->
<!-- POST /books -->
<!-- ``` -->

<!-- ## Response -->
<!-- ```json -->
<!-- { -->
<!--   "title": "book title", -->
<!--   "author": "someone", -->
<!--   "publisher": "someone", -->
<!--   "issueDate": "2015-01-01" -->
<!-- } -->
<!-- ``` -->

<!-- |フィールド名|内容         | -->
<!-- |----------|------------| -->
<!-- |title     |タイトル     | -->
<!-- |author    |著者         | -->
<!-- |publisher |出版社       | -->
<!-- |issueDate|発行日        | -->


----
## テストデータ作成
```ruby
# bin/rails c
pry(main)> FactoryGirl.create(:book)
```