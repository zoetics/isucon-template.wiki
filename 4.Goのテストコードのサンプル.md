```
package main

 import (
	"database/sql"
	"github.com/DATA-DOG/go-sqlmock"
	"github.com/gorilla/sessions"
	"log"
	"net/http"
	"net/http/httptest"
	"net/url"
	"os"
	"regexp"
	"strings"
	"testing" // テストで使える関数・構造体が用意されているパッケージをimport
)

 /**
  ログインページの表示確認
*/
func TestGetLoginPage(t *testing.T) {

 	r, err := http.NewRequest("GET", "/login", nil)
	if err != nil {
		t.Fatal(err)
	}

 	// レスポンス準備
	w := httptest.NewRecorder()

 	// リクエスト実行
	handler := http.HandlerFunc(GetLogin)
	handler.ServeHTTP(w, r)

 	// レスポンスのステータスコードが期待通りか確認
	if status := w.Code; status != http.StatusOK {
		t.Errorf("handler returned wrong status code: got %v want %v",
			status, http.StatusOK)
	}

 	message := "高負荷に耐えられるSNSコミュニティサイトへようこそ!"

 	if ! strings.Contains(w.Body.String(), message) {
		t.Errorf("%v is not found", message)
	}
}

 /*
 セッションテスト
*/
func TestSession(t *testing.T) {

 	ssecret := os.Getenv("ISUCON5_SESSION_SECRET")
	store = sessions.NewCookieStore([]byte(ssecret))
	r, _ := http.NewRequest("GET", "/", nil)
	w := httptest.NewRecorder()

 	//セッション作成
	session, err := store.New(r, "isucon5q-go.session")
	if err != nil {
		t.Fatal("failed to create session", err)
	}

 	//作ったセッションを使う
	userId := 1
	session = getSession(w, r)
	session.Values["user_id"] = userId
	session.Save(r, w)

 	//テスト対象のgetSessionメソッド
	session = getSession(w, r)

 	if userId != session.Values["user_id"] {
		t.Fatal("failed to set session value", session.Values["user_id"])
	}
}

 /**
DB Mockテスト
*/
func TestMockDB(t *testing.T) {

 	//DBコネクションモック
	db, mock, err := sqlmock.New()
	if err != nil {
		t.Fatalf("an error '%s' was not expected when opening a stub database connection", err)
	}
	defer db.Close()

 	//モックで返すユーザーデータ
	mockUser := User{
		ID:          1,
		AccountName: "james",
		NickName:    "hage",
		Email:       "test@example.com",
	}

 	//想定されるクエリと、レスポンスの定義
	mock.ExpectQuery(regexp.QuoteMeta("SELECT u.id AS id, u.account_name AS account_name, u.nick_name AS nick_name, u.email AS email FROM users u JOIN salts s ON u.id = s.user_id WHERE u.email = ? AND u.passhash = SHA2(CONCAT(?, s.salt), 512")).
		WillReturnRows(sqlmock.NewRows([]string{"ID", "AccountName", "NickName", "Email"}).AddRow(mockUser.ID, mockUser.AccountName, mockUser.NickName, mockUser.Email))

 	query := `SELECT u.id AS id, u.account_name AS account_name, u.nick_name AS nick_name, u.email AS email
FROM users u
JOIN salts s ON u.id = s.user_id
WHERE u.email = ? AND u.passhash = SHA2(CONCAT(?, s.salt), 512)`
	//query := `SELECT * FROM users`
	row := db.QueryRow(query, "", "")
	user := User{}
	err = row.Scan(&user.ID, &user.AccountName, &user.NickName, &user.Email)
	if err != nil {
		if err == sql.ErrNoRows {
			checkErr(ErrAuthentication)
		}
		checkErr(err)
	}

 	//想定される値がレスポンスが返されることの確認
	if mockUser.NickName != user.NickName {
		t.Fatal("failed to create session", err)
	}
}

 /**
  DBMockを使ったログインテスト
 */
func TestPostLogin(t *testing.T) {

 	//モックのDBコネクション
	mockDB, mock, err := sqlmock.New()
	if err != nil {
		t.Fatalf("an error '%s' was not expected when opening a stub database connection", err)
	}
	defer mockDB.Close()

 	//モックのDBコネクションを、appに定義されてるやつに格納してこっちを使うようにする
	db = mockDB

 	//レスポンスのモック
	mockUser := User{
		ID:          1,
		AccountName: "james",
		NickName:    "hage",
		Email:       "test@example.com",
	}
	mock.ExpectQuery(regexp.QuoteMeta("SELECT u.id AS id, u.account_name AS account_name, u.nick_name AS nick_name, u.email AS email FROM users u JOIN salts s ON u.id = s.user_id WHERE u.email = ? AND u.passhash = SHA2(CONCAT(?, s.salt), 512")).
		WillReturnRows(sqlmock.NewRows([]string{"ID", "AccountName", "NickName", "Email"}).AddRow(mockUser.ID, mockUser.AccountName, mockUser.NickName, mockUser.Email))

 	//HTTP リクエストパラメータ作成
	values := url.Values{}
	values.Set("email", "test@example.com")
	values.Add("password", "password")

 	r, err := http.NewRequest("POST", "/login", strings.NewReader(values.Encode()))
	if err != nil {
		t.Fatal(err)
	}

 	// レスポンス準備
	w := httptest.NewRecorder()

 	// リクエスト実行
	handler := http.HandlerFunc(PostLogin)
	handler.ServeHTTP(w, r)

 	// ログインできたらリダイレクトされる
	if status := w.Code; status != http.StatusSeeOther {
		t.Errorf("handler returned wrong status code: got %v want %v",
			status, http.StatusSeeOther)
	}

 	//ログインできたのでセッションの確認
	session := getSession(w, r)
	log.Println(session.Values["user_id"])

 	//モックのIDと、セッションに格納されたIDを比較
	if mockUser.ID != session.Values["user_id"] {
		t.Fatal("failed to create session", err)
	}
}
```