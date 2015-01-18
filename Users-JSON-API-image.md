# ユーザ一覧

## Request

```json
GET /users
GET /users.json
```

## Response

```json
{ "users" :[
  {
    "id":        123,
    "firstName": "小太郎",
    "lastName":  "山田",
    "createdAt": "2014-12-23T06:30:33.239Z",
    "memo":      "ここはメモよ"
  },
  {
    "id":        124,
    "firstName": "小次郎",
    "lastName":  "佐々木",
    "createdAt": "2014-12-23T06:30:33.239Z",
    "memo":      "ほげほげほげほげ。。。"
  }
]}
```

# ユーザ詳細

## Request

* :id : ユーザID

```json
GET /users/:id
GET /users/:id.json
```

## Response

```json
{ "user": {
  "id":        123,
  "firstName": "小太郎",
  "lastName":  "山田",
  "createdAt": "2014-12-23T06:30:33.239Z",
  "memo":      "ここはメモよ"
}}
```

---
## テストデータ作り方
```ruby
# bin/rails c
pry(main)> FactoryGirl.create(:user)
```


# ユーザ新規登録画面

## Request

```
POST /users/
```

## Receave

```json
{ "user": {
  "first_name": "jhon",
  "last_name": "qui",
  "memo": "veritatis"
}}
```

## Response

```json
{ "user": {
  "id":        123,
  "firstName": "小太郎",
  "lastName":  "山田",
  "createdAt": "2014-12-23T06:30:33.239Z",
  "memo":      "ここはメモよ"
}}
```

# ユーザ更新登録画面

## Request

```
PATCH /users/:id
```

## Receave

```json
{ "user": {
  "first_name": "jhon",
  "last_name": "qui",
  "memo": "veritatis"
}}
```

## Response
```
PATCH users/123 の場合
```
```json
{ "user": {
  "id":        123,
  "firstName": "jhon",
  "lastName":  "qui",
  "createdAt": "2014-12-23T06:30:33.239Z",
  "memo":      "veritatis"
}}
```