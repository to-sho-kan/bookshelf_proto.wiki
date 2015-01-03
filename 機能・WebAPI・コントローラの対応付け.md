**自由に編集していきましょう!!**

# 機能
	1.ユーザーが新規登録/登録情報編集できること
	2.管理者が本を追加/編集/削除できること
	3.本の貸借操作を実現できること
	4.本の貸借状況/履歴を確認できること

# 画面一覧

### ナビゲーションバー
	index.html
	navCtrl
	1.ホーム
		利用者・管理者
	2.プロフィール
		利用者
	3.書籍
		利用者・管理者
	4.借用中確認・履歴
		利用者
	5.ログアウト
		利用者・管理者
	6.ユーザー新規登録
		利用者
	7.貸出操作
		管理者
	
### 共通
	0.ルート
		/
		common/root.html
		rootCtrl
	1.ログイン
		/login/
		common/login.html
		loginCtrl
	2.ユーザー登録
		/user/new/
		common/userRegister.html
		userRegisterCtrl
	3.書籍一覧・検索
		/book/
		common/bookList.html
		bookListCtrl
	4.書籍詳細・貸出
		/book/:bookId/
		common/bookDetail.html
		bookDetailCtrl
	5.ログアウト
		/logout/
		common/logout.html
	6.404
		/404/
		404.html
	7.Server Error
		/error/
		Error.html
	8.権限が無い
		/noAuthorization/
		noAuthorization.html

### 利用者
	1.ホーム
		/home/
		client/home.html
		homeCtrl
	2.プロフィール確認
		/profile/:userId/
		client/profile.html
		profileCtrl
	3.プロフィール編集
		/profile/:userId/edit/
		client/profile.html
		profileEditCtrl
	4.借用中・履歴一覧・返却
		/rental/:userId/
		client/rental.html
		rentalListCtrl

### 管理者
	1.管理者ホーム
		/admin/
		admin/admin.html
		adminCtrl
	2.ユーザー一覧・検索
		/user/
		admin/userList.html
		userListCtrl
	3.ユーザー確認
		/user/:userId/
		admin/user.html
		userCtrl
	4.ユーザー編集
		/user/:userId/edit/
		admin/user.html
		userEditCtrl
	5.書籍新規
		/book/new/
		admin/book.html
		bookNewCtrl
	6.書籍編集
		/book/:bookId/edit/
		admin/book.html
		bookEditCtrl
	7.貸借操作
		/operation/
		admin/rentalOperation.html
		rentalOperationCtrl

# テーブル定義
	1.User(利用者・管理者マスタ)
	2.Book(書籍マスタ)
	3.Library(蔵書マスタ)
	4.Rental(貸借データ)

----

# WebAPI一覧

`/api/xxx` みたいにするかどうかは別途検討しましょう！

## ログイン・ログアウト
	1.ログイン
		POST /api/login/
	2.ログアウト
		POST /api/logout/

## ユーザー
	1.一覧
		GET /users
		GET /users.json
	2.詳細
		GET /users/:userId
		GET /users/:userId.json
	3.登録
		POST /users
		POST /users.json
	4.登録
		PATCH /users/:userId
		PATCH /users/:userId.json
	5.削除

## 書籍
	1.一覧
		GET /books
		GET /books.json
	2.詳細
		GET /books/:bookId
		GET /books/:bookId.json
	3.登録
		POST /books
		POST /books.json
	4.更新
		PATCH /books/:bookId
		PATCH /books/:bookId.json
	5.削除

## 貸借
	1.一覧
		GET /users/:userId/books
		GET /users/:userId/books.json
	2.借用
		POST /users/:userId/books
		POST /users/:userId/books.json
	3.返却
		PATCH /users/:userId/books/:bookId
		PATCH /users/:userId/books/:bookId.json
