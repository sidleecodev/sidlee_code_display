# Vue × Flask 會員待辦管理系統｜程式學習筆記

> 閱讀版本：第五階段最終驗證版 `Vuejs_todos_with_member.html`（phase5_validation），搭配 Render 自動初始化版 Flask（render_ready）。行號以前端原始檔為準；本機後續修改可能使行號不同。程式片段有重新縮排，標示「示意」者為教學範例，不是完整原始碼。

## 1. 整體架構與功能索引

| 層級 | 技術 | 負責事項 |
|---|---|---|
| 畫面 | HTML、Bootstrap | 表單、導覽、列表、驗證圖示 |
| 前端控制 | Vue 3 Options API | 資料狀態、畫面切換、事件處理 |
| API 串接 | Axios | HTTP 請求、JSON、Token、錯誤處理 |
| 操作提示 | SweetAlert2 | 成功、失敗、確認視窗 |
| 後端 | Flask | 身分驗證、權限、輸入驗證、SQL |
| 資料庫 | SQLite | 儲存會員與待辦，透過 user_id 關聯 |

| 原始碼位置（約） | 功能名稱 | 主要內容 |
|---|---|---|
| 1–35 | CSS 與設定 | 網頁樣式 |
| 36–169 | Navbar、待辦介面 | 新增、編輯、勾選、篩選 |
| 175–250 | 會員管理 | 會員列表、個人資料、共用表單 |
| 256–390 | 登入相關介面 | 登入、註冊、忘記密碼、重設 |
| 400–429 | 設定、data、computed | API 網址、狀態與衍生資料 |
| 430–537 | 共用工具、會員驗證 | SweetAlert2、Token、登入登出 |
| 540–606 | 表單驗證 | Regex、Blur、帳號重複檢查 |
| 607–754 | 會員 CRUD | 會員查詢、編輯、刪除 |
| 757–915 | 待辦 CRUD | 待辦查詢、修改、資料同步 |
| 915–917 | mounted、mount | 啟動 Vue、恢復登入 |

## 2. data() 與 busy：操作狀態管理（問題 1）

| 變數 | 類型／初始值 | 用途 |
|---|---|---|
| page | String：'login' | 記錄目前頁面 |
| currentUser | null，登入後為 Object | 目前會員資料 |
| token | String：'' | API 身分驗證 |
| checking | Boolean：true | 是否正在確認登入狀態 |
| busy | Boolean：false | 是否正在執行受控操作 |
| loadingTodos、loadingMembers | Boolean：false | 是否正在載入列表 |
| readyTodos、readyMembers | Boolean：false | 是否成功取得列表 |
| todos、members、memberRows | Array：[] | 待辦、會員選單、會員管理列表 |
| newTodo、editTitle | String：'' | 新增文字、編輯暫存文字 |
| editingId | null 或 Number | 正在編輯的待辦 ID |

### busy 如何避免重複送出？

假設使用者連續按兩次新增，如果沒有鎖定，就可能送出兩次 POST，造成資料庫新增兩筆相同任務。

```javascript
async run(action) {
    if (this.busy) return;
    this.busy = true;
    try {
        await action();
    } catch (e) {
        this.fail(e);
    } finally {
        this.busy = false;
    }
}
```

| 執行階段 | busy | 作用 |
|---|---|---|
| 尚未操作 | false | 允許送出 |
| 進入方法 | true | 鎖定操作 |
| API 執行期間 | true | 再次呼叫時直接 return |
| 成功或失敗後 | false | finally 解除鎖定 |

HTML 可以使用 `:disabled="busy"` 停用按鈕，JS 中的 `if (this.busy) return;` 則是另一層防護。`run()`、`todoAction()`、`memberAction()` 都採用這種概念。busy 不等於 loadingTodos，也不是整個系統的資料庫鎖；其他瀏覽器仍可發送請求。後端仍須處理重複提交及並行操作。

## 3. Vue 畫面切換與一頁式網站（問題 5）

| 語法／功能 | 用途 | 範例 |
|---|---|---|
| v-if | 條件成立才渲染區塊 | checking |
| v-else-if | 前方條件不成立才繼續判斷 | currentUser && page === 'todos' |
| v-else | 前面的條件全部不成立 | 未登入介面 |
| v-for | 根據陣列產生多筆元素 | 待辦列表 |
| v-model | 表單與 Vue 資料雙向綁定 | newTodo |
| :disabled | 動態停用 | busy 或沒有權限 |
| @click、@change | 監聽操作事件 | 編輯、勾選 |
| @submit.prevent | 攔截表單送出，不讓瀏覽器預設跳頁 | login、saveMember |

原始碼第 60、63、175、256–359 行的結構可簡化為：

```html
<div v-if="checking">驗證登入狀態中</div>
<section v-else-if="currentUser && page === 'todos'">待辦管理</section>
<section v-else-if="currentUser">會員管理／個人資料</section>
<section v-else>
    <form v-if="page === 'login'">登入</form>
    <form v-else-if="page === 'register'">註冊</form>
    <form v-else-if="page === 'forgot'">忘記密碼</form>
    <form v-else-if="page === 'reset'">重設密碼</form>
</section>
```

| 操作 | 狀態變化 | 顯示結果 |
|---|---|---|
| 網頁剛載入 | checking = true | 驗證登入 |
| 登入成功 | currentUser 有資料，page = 'todos' | 待辦管理 |
| 點擊會員管理 | page = 'members' | 會員管理／個人資料 |
| 登出 | currentUser = null，page = 'login' | 登入表單 |

這是 SPA（Single Page Application，單頁應用程式）的一種做法：同一份 HTML 透過資料狀態切換不同功能，不必重新下載另一個頁面。與只靠錨點捲動的單頁履歷不同。此專案沒有 Vue Router，因此未提供獨立頁面路由及完整的瀏覽器上一頁／下一頁歷史控制。`v-if` 本身不是 SPA 的必要條件，也可搭配 Router。

## 4. Axios 與 const { data }（問題 4、6）

```javascript
const API_URL = 'http://127.0.0.1:4004';
const api = axios.create({ baseURL: API_URL, timeout: 10000 });
```

部署時將 API_URL 換成 `https://course-flask-member-api.onrender.com`。目前手上的 HTML 仍為本機網址。

| 功能名稱 | 用途 |
|---|---|
| axios.create() | 建立共用 Axios 實例 |
| baseURL | 自動補上 API 基礎網址 |
| timeout | 超過 10000 毫秒未完成則視為請求錯誤 |
| auth() | 回傳帶有 Auth-Token 的設定物件 |
| params | 轉換成 URL 查詢參數 |
| await | 等待 Promise 完成後再執行下一步 |

### const { data } 是什麼？

物件解構賦值（Object Destructuring），依屬性名稱取出資料。

```javascript
const response = await api.get('/todos', this.auth());
const data = response.data;
```

等同於：

```javascript
const { data } = await api.get('/todos', this.auth());
```

| Axios 回傳物件屬性 | 內容範例 |
|---|---|
| response.status | 200（Number） |
| response.data | { message: '取得待辦成功', todos: [...] }（Object） |
| response.headers | HTTP 回應標頭 |
| response.config | 本次請求的設定 |

`const { data }` 不是 Vue 專用語法，也不是在宣告一個名為 `{data}` 的物件。它只取出名為 data 的屬性。可同時寫 `const { data, status } = response;`，或重新命名 `const { data: result } = response;`。如果沒有該屬性，通常得到 undefined。

`const { auth_token, ...user } = data.user;` 則是取出 Token，並將剩餘屬性組成新的 user 物件。

### HTTP 方法與傳遞資料的位置

| 方法 | Axios 寫法（示意） | 傳遞資料 |
|---|---|---|
| GET | api.get('/todos', { ...this.auth(), params }) | 查詢參數與 Headers |
| POST | api.post('/todos', { title: '讀書' }, this.auth()) | JSON Body 與 Headers |
| PATCH | api.patch('/todos/5', { completed: true }, this.auth()) | JSON Body 與 Headers |
| DELETE | api.delete('/todos/5', this.auth()) | 路徑 ID 與 Headers |

Flask 使用 `request.get_json()` 取得 JSON Body、`request.args` 取得查詢參數、`request.headers.get('Auth-Token')` 取得 Token。Axios 在此使用物件作為 POST/PATCH Body，會將它序列化為 JSON。後端透過 jsonify 回傳 JSON，Axios 再將回應解析為 JS 資料。

## 5. 登入、登出與狀態恢復

| 功能名稱 | API／用途 |
|---|---|
| register() | POST /member，驗證表單、註冊、回登入頁 |
| login() | POST /member/login，取得會員與 Token |
| auth() | 組合 Headers，讓後續 API 辨識身分 |
| restore() | GET /member/checktoken，確認舊 Token 是否有效 |
| mounted() | Vue 啟動後呼叫 restore() |
| logout() | 確認後 POST /member/logout，再清除狀態 |
| clearSession() | 清除 Token、會員、待辦與會員列表 |
| go(page) | 切換頁面並清理敏感表單暫存 |
| clearReset() | 清除 challenge、模擬碼及重設欄位 |

登入核心片段（重新縮排）：

```javascript
const { data } = await api.post('/member/login', {
    username: this.loginUsername,
    password: this.loginPassword
});
const { auth_token, ...user } = data.user;
this.token = auth_token;
sessionStorage.setItem(TOKEN_KEY, this.token);
this.currentUser = user;
this.page = 'todos';
```

| 問題 | 解法 |
|---|---|
| 後端不知道後續請求是誰 | 每次附上 Auth-Token |
| F5 後 Vue 資料消失 | sessionStorage 保存 Token，再向後端驗證 |
| Token 已失效 | 401 時清空狀態並要求重新登入 |
| 登出時舊 Token 仍可使用 | 呼叫後端登出使其失效 |

sessionStorage 通常可跨同一分頁的重新整理，但不保證關閉分頁後仍保留，也不免疫 XSS。

## 6. 三種會員權限與回傳型別（問題 2、6）

### 原始碼的權限函式

| 功能名稱 | 回傳運算式／主要判斷 | 回傳型別 | 用途 |
|---|---|---|---|
| isAdmin（computed） | ['admin', 'super_admin'].includes(this.currentUser?.role) | Boolean | 管理員介面與會員選單 |
| isOwner(item) | item.user_id === this.currentUser?.id | Boolean | 是否為待辦本人 |
| canEdit(item) | this.isOwner(item) \|\| this.currentUser?.role === 'super_admin' | Boolean | 待辦編輯／刪除 |
| canEditMember(member) | member.id === this.currentUser.id \|\| this.currentUser.role === 'super_admin' | Boolean | 修改會員 Email |
| canChangeRole(member) | this.currentUser.role === 'super_admin' && member.role !== 'super_admin' | Boolean | 修改會員等級 |
| canDeleteMember(member) | member.role !== 'super_admin' && this.canEditMember(member) | Boolean | 刪除會員 |
| roleName（computed） | 角色對照表查詢，找不到則 '' | String | 目前角色中文名稱 |
| roleLabel(role) | 角色對照表查詢，找不到則回傳 role | 通常 String（role 須為字串） | 指定角色中文名稱 |
| otherMembers（computed） | this.members.filter(...) | Array | 排除本人的會員列表 |

`isAdmin` 是 computed，使用 `this.isAdmin`，而非 `this.isAdmin()`；`isOwner(item)` 是 methods，需要傳入待辦物件。會員權限方法假設 currentUser 已存在，不能任意在未登入時呼叫。

### 實際回傳範例

假設待辦 A 的 user_id = 3（member01），目前登入者可能是 id=1 的 super_admin、id=2 的 admin、id=3 的 member。

| 登入者 | isAdmin | isOwner(A) | canEdit(A) | 可否勾選 A |
|---|---|---|---|---|
| 預設管理員 id=1 | true | false | true | 否 |
| 一般管理員 id=2 | true | false | false | 否 |
| 一般會員 id=3 | false | true | true | 是 |
| 一般會員 id=4 | false | false | false | 否，且後端不應回傳 A |

| 登入者 | 目標會員 | canEditMember | canChangeRole | canDeleteMember |
|---|---|---|---|---|
| super_admin | 一般會員 | true | true | true |
| super_admin | 自己 | true | false | false |
| admin | 自己 | true | false | true |
| admin | 其他一般會員 | false | false | false |
| member | 自己 | true | false | true |

### 如何自己判斷回傳內容？

先找 return，再查看運算式的最外層語法，最後代入實際資料。

| 語法 | 常見回傳型別 | 例子 |
|---|---|---|
| ===、!==、>、< | Boolean | 3 === 3 → true |
| includes()、正規表達式 test() | Boolean | ['admin'].includes('member') → false |
| !、!! | Boolean | !'' → true；!!'abc' → true |
| &&、\|\| | 不一定是 Boolean，會回傳其中一個運算元 | false \|\| '備用值' → '備用值' |
| ?. | 依屬性型別，物件不存在時 undefined | currentUser?.role |
| filter() | Array | [1,2,3].filter(n => n > 1) → [2,3] |
| find() | 找到的元素，否則 undefined | [1,2].find(n => n === 2) → 2 |
| 物件字面值 | Object | return { headers: {...} } |
| return '文字' | String | return '一般會員' |
| 沒有 return 或 return; | undefined | 一般同步函式 |
| async function | Promise | async 函式 return true，await 後才取得 true |

本專案的 canEdit() 雖使用 `||`，但左右都是布林運算式，所以回傳 Boolean。

### 用 Console 自己測試（示意）

```javascript
const currentUser = { id: 1, role: 'super_admin' };
const item = { id: 5, user_id: 3, completed: false };
const isOwner = item.user_id === currentUser.id;
const canEdit = isOwner || currentUser.role === 'super_admin';
console.log(isOwner, typeof isOwner); // false, boolean
console.log(canEdit, typeof canEdit); // true, boolean
```

`typeof` 判斷基本型別；`Array.isArray(value)` 判斷陣列（typeof 陣列會顯示 object）；`value === null` 判斷 null（typeof null 也會顯示 object）。也可以在原始方法中暫時加入 console.log 或用 F12 Sources 設中斷點，觀察 this、item 與回傳值。不要在公開版本印出密碼或 Token。

### 為什麼不能只用 v-if 限制權限？

| 層級 | 實際限制 |
|---|---|
| Vue v-if | 隱藏無權限的按鈕 |
| Vue :disabled | 禁止介面操作 |
| Flask check_auth_token() | 從 Token 確認實際登入者 |
| Flask can_view()、can_edit() | 驗證資料擁有者與角色 |
| Flask 完成狀態判斷 | 即使 super_admin 也不能勾選他人的待辦 |

使用者可繞過畫面直接透過 Postman 發送 PATCH /todos/5。後端仍需回傳 403，不能相信前端傳來的 role 或 user_id 就是真實身分。本專案後端查詢也會限制可見資料，不是先下載全部再隱藏。

## 7. 待辦新增與資料庫寫入（問題 6）

| 功能名稱 | 用途 |
|---|---|
| initTodos() | 初始化待辦狀態、預設新增擁有者為自己 |
| refreshTodos() | 管理員先取得會員選單，再載入待辦 |
| fetchTodos() | GET /todos，傳送篩選條件並更新列表 |
| changeFilters()、setStatus() | 改變篩選、取消編輯、重新查詢 |
| validTitle() | trim 後驗證 1～100 字及禁止控制字元 |
| addTodo() | 驗證文字，POST /todos |
| editTodo(item) | 記錄 editingId、暫存 editTitle |
| cancelEdit() | 清除編輯暫存，不修改原資料 |
| saveTodo(item) | PATCH /todos/{id}，更新 title |
| toggleTodo(item,event) | PATCH /todos/{id}，更新 completed |
| deleteTodo(item) | 確認後 DELETE /todos/{id} |
| clearCompleted() | DELETE /todos/completed，清除自己的已完成待辦 |
| resetTodos() | 清空待辦狀態 |
| todoAction(action) | 共用寫入、刷新、提示與錯誤處理 |
| todoFail(error) | 401 時清除登入，其他錯誤交給 fail() |

新增流程的前端核心（原始碼第 855 行）：

```javascript
async addTodo() {
    if (!this.validTitle(this.newTodo))
        return this.show('待辦文字格式錯誤', 'danger');
    await this.todoAction(async () => {
        const body = { title: this.newTodo.trim() };
        if (this.isAdmin)
            body.user_id = Number(this.newOwner);
        const { data } = await api.post('/todos', body, this.auth());
        this.newTodo = '';
        return data.message;
    });
}
```

| 順序 | 執行位置 | 實際處理 |
|---|---|---|
| 1 | HTML | v-model 將輸入文字同步至 newTodo |
| 2 | Vue addTodo() | 檢查文字，建立 JSON Body |
| 3 | Axios | POST /todos，附加 Auth-Token |
| 4 | Flask todo_add() | 驗證 Token、JSON、title、user_id |
| 5 | Flask 權限判斷 | 沒傳 user_id 就使用本人 ID；有指定則驗證是否可替該會員新增 |
| 6 | SQLite | INSERT 新增資料並提交交易 |
| 7 | Flask | 回傳 201、message、todo |
| 8 | Vue todoAction() | GET /todos，再將伺服器資料更新到 this.todos |
| 9 | HTML | Vue 重新渲染列表、SweetAlert2 提示 |

後端真正寫入資料的核心：

```python
cur = conn.execute(
    'INSERT INTO todos(user_id,title) VALUES (?,?)',
    (owner, data['title'].strip())
)
```

原始碼使用 `with closing(connect_db()) as conn, conn:` 管理連線與交易，正常離開交易區塊會提交，例外則回滾。SQL 使用 `?` 參數化查詢而不是拼接輸入文字。Flask 是寫入資料庫的一方，Vue 不直接操作 SQLite。

## 8. v-model、toggleTodo 與前後端同步（問題 3、6）

### 為什麼不是直接用 v-model？

| 寫法 | 效果 |
|---|---|
| v-model="item.completed" | 使用者勾選時立即改變 Vue 中的 item.completed |
| :checked="item.completed" | 由 Vue 資料決定勾選狀態，單向綁定 |
| @change="toggleTodo(item, $event)" | 監聽使用者操作，由方法決定是否送出 API |

v-model 不是不能搭配 API，只是它本身不會等待後端成功。若採用 v-model，就要另外記錄舊值、呼叫 API，失敗時復原或重新查詢（稱為樂觀更新的一種做法）。目前採用先等待後端確認的方式，比較直觀。

原始碼第 149 行（省略樣式及 aria-label）：

```html
<input type="checkbox"
    :checked="item.completed"
    :disabled="busy || !isOwner(item)"
    @change="toggleTodo(item, $event)">
```

原始碼第 886–896 行：

```javascript
async toggleTodo(item, event) {
    const completed = event.target.checked;
    // 不使用 v-model 直接改資料；等待 API 成功後重新讀取。
    event.target.checked = item.completed;
    if (!this.isOwner(item))
        return;
    await this.todoAction(async () => {
        const { data } = await api.patch(
            `/todos/${item.id}`,
            { completed },
            this.auth()
        );
        return data.message;
    });
}
```

假設待辦 id=5，原本 item.completed=false，使用者勾選。

| 程式碼 | 做了什麼？ | 此時的值 |
|---|---|---|
| item | 傳入目前那筆待辦物件 | { id:5, user_id:3, completed:false, ... } |
| event / $event | 瀏覽器 change 事件 | event.target 是 Checkbox |
| const completed = event.target.checked | 記錄使用者想要的值 | completed=true |
| event.target.checked = item.completed | 將 DOM 勾選框復原到原本狀態 | Checkbox=false，item.completed=false |
| if (!this.isOwner(item)) return | 檢查是否本人，不是就停止 | 本人才繼續 |
| this.todoAction(async () => {...}) | 將這次 API 操作以函式當作參數傳入 | 由共用方法執行 |
| api.patch(...) | 送出 PATCH /todos/5 | Body：{ completed:true } |
| return data.message | 回傳後端的操作提示 | '待辦更新成功'（String；async 以 Promise 包裝） |
| fetchTodos() | 共用方法重新向 API 讀取 | this.todos 更新，item.completed 為 true |
| :checked | Vue 依照新資料顯示勾選 | Checkbox=true |

注意 `{ completed }` 是物件屬性的簡寫，等同 `{ completed: completed }`。

### 是否每種 CRUD 都需要對應方法？

通常會有不同的方法負責整理各自的資料、檢查條件及呼叫 API，但不必重複寫整套共用流程，也不代表每個 HTTP 方法一定要獨立函式。此專案採用下列分工：

| 操作 | 個別方法 | 特有處理 | 共用流程 |
|---|---|---|---|
| 新增 | addTodo() | 驗證 title，決定 user_id | todoAction() |
| 修改文字 | saveTodo() | 驗證 editTitle、取消編輯 | todoAction() |
| 勾選 | toggleTodo() | 先復原勾選框、驗證本人 | todoAction() |
| 刪除 | deleteTodo() | 權限與刪除確認 | todoAction() |
| 清除完成 | clearCompleted() | 批次刪除確認 | todoAction() |
| 查詢 | fetchTodos() | 組合篩選參數 | 不經 todoAction()，避免遞迴 |

### 共用 todoAction() 如何運作？

| 原始碼邏輯（831–854 行）                                                   | 用途                      |
| ------------------------------------------------------------------ | ----------------------- |
| if (this.busy \|\| this.loadingTodos \|\| !this.readyTodos) return | 正在操作、載入中或未成功取得列表時不寫入    |
| this.busy = true                                                   | 鎖定操作                    |
| const message = await action()                                     | 執行傳入的函式，等待 API 結果       |
| await this.fetchTodos()                                            | 寫入成功後重新取得最新資料           |
| await this.show(message)                                           | 顯示成功訊息                  |
| 內層 catch                                                           | 寫入成功但重新讀取失敗，顯示警告或處理 401 |
| 外層 catch                                                           | 寫入請求報錯，交給 todoFail()    |
| finally                                                            | busy = false，解除鎖定       |

### API 失敗時，畫面與資料庫一定一致嗎？

| 情況 | 目前的處理 |
|---|---|
| 寫入被後端拒絕（例如 403、400） | 不更新列表中的完成狀態，顯示錯誤 |
| 寫入成功、重新查詢成功 | 以後端資料更新畫面 |
| 寫入成功、重新查詢失敗 | readyTodos=false，提示資料重新載入失敗，請 F5 |
| 請求逾時／網路斷線 | 不知道後端是否已提交；畫面暫保留舊資料，應重新查詢確認，不能假定一定沒寫入 |
| 其他人同時修改 | 畫面可能落後，F5 或下一次 CRUD 後重新查詢 |

因此本設計可以降低資料不同步，但不是保證任何時刻都完全一致。若逾時後直接重試 POST，可能新增重複任務；正式系統可再考慮冪等設計。此版未做即時同步。

## 9. 表單驗證、非同步帳號檢查

| 功能名稱 | 回傳型別／用途 |
|---|---|
| USERNAME、PASSWORD、EMAIL | RegExp 物件，儲存格式規則 |
| fieldState(form) | Object：draft、errors、checked，共用兩套表單 |
| fieldClass(form,field) | Object：is-valid、is-invalid 的布林設定 |
| clearField(form,field) | 清除欄位驗證狀態，無明確回傳值 |
| validateField(form,field) | Promise<Boolean>：驗證單一欄位 |
| validateFields(form,fields) | Promise<Boolean>：逐項驗證全部必要欄位 |
| memberFieldClass()、clearMemberField()、validateMemberField() | 會員表單使用的包裝方法 |

| 欄位 | 規則 |
|---|---|
| 帳號 | /^[A-Za-z0-9_]{3,20}$/，另查詢帳號是否可用 |
| 密碼 | 8～64 字、含英文字母及數字、不含空白 |
| Email | 基本格式，最多 254 字 |
| 確認密碼 | 與密碼相同且不可空白 |
| 待辦文字 | trim 後 1～100 字，禁止控制字元 |

| 事件 | 處理 |
|---|---|
| @focus | 清除舊的勾叉 |
| @blur | 離開輸入框才驗證 |
| :class | Bootstrap is-valid／is-invalid |
| submit | 再次驗證所有必要欄位 |

帳號檢查先執行 Regex，再呼叫 GET /member/check-username?username=...。正式 POST /member 仍會檢查重複，因為檢查與送出之間可能有人搶先註冊。

非同步競爭條件：先檢查 member01，後改成 newuser，舊請求卻比較晚回傳。程式使用 `const checkId = Symbol(field)`，將每次檢查記上唯一識別值，回傳時確認 checked 物件、checkId 及欄位值仍符合，才更新驗證結果。不是最新請求就 return false，避免舊結果覆蓋新結果。

## 10. 會員管理 CRUD

| 功能名稱 | 用途／API |
|---|---|
| openMembers() | 切換會員管理／個人資料 |
| openTodos() | 切換待辦管理 |
| fetchMembers() | 管理員 GET /member；會員 GET /member/{id} |
| filteredMembers（computed） | 依帳號與 Email 搜尋，回傳 Array |
| viewMember(member) | GET /member/{id}，SweetAlert2 詳情 |
| editMember(member,mode) | 設定共用表單模式與暫存資料 |
| resetMemberForm() | 清除表單資料與驗證狀態 |
| closeMemberForm() | 關閉並清空表單 |
| resetMemberState() | 清除會員管理狀態 |
| saveMember() | 根據 mode 選擇新增／更新 API |
| deleteMember() | 確認後 DELETE /member/{id} |
| memberAction(action) | 共用操作鎖、更新列表、錯誤及提示 |

| memberForm | 顯示欄位 | 對應 API |
|---|---|---|
| create | 帳號、Email、密碼、確認密碼 | POST /member |
| email | Email | PATCH /member/{id} |
| password | 密碼、確認密碼 | PATCH /member/{id}/password |
| role | 會員等級 | PATCH /member/{id}/role |

透過 v-if 共用一份表單，saveMember() 根據 mode 決定 API。修改自己的密碼或刪除自己的帳號後清除登入狀態。一般會員的個人資料也是共用會員管理區塊，而非獨立 HTML。

## 11. 忘記密碼與其他共用功能

| 功能名稱 | 用途 |
|---|---|
| forgotPassword() | POST /member/forgot-password，取得 code 與 challenge |
| resetPassword() | 驗證六位數代碼與密碼，POST /member/reset-password |
| show(message,type) | 統一 SweetAlert2，回傳 Swal.fire 的 Promise |
| confirmAction(title,text,buttonText) | 確認或取消，await 後取得 Boolean |
| fail(error) | 取得 error.response?.data?.error 或預設錯誤訊息 |
| run(action) | 共用 busy、try/catch/finally |

忘記密碼是展示用模擬驗證碼，僅限後端認定的 member01、member02，並須符合指定 Email 與角色。直接顯示驗證碼不是實際 Email 所有權驗證，不適合正式會員服務。

| HTTP 狀態／錯誤 | 意義 |
|---|---|
| 200、201 | 查詢／更新成功、建立成功 |
| 400 | 輸入資料不符合規格 |
| 401 | 未登入或 Token 失效（部分登入錯誤在此專案使用 400） |
| 403 | 權限不足 |
| 404 | 找不到資源 |
| 409 | 帳號重複 |
| 429 | 請求過於頻繁 |
| 5xx | 伺服器錯誤 |
| 沒有 response | 可能是網路、CORS、逾時等，不能僅據此判定資料庫沒更新 |

## 12. 面試問答整理（問題 6）

| 問題 | 建議理解後用自己的話回答 |
|---|---|
| 前端如何將資料傳給 Flask？ | Vue 用 v-model 或事件取得資料，Axios 依 REST API 規格傳送 HTTP 請求。POST/PATCH 送 JSON Body，GET 使用 params，身分驗證透過 Auth-Token Header。Flask 解析請求，驗證並回傳 JSON，Vue 再更新資料。 |
| 為什麼不能只用 v-if 限制權限？ | v-if 只影響畫面，使用者可繞過前端直接呼叫 API。後端必須從 Token 取得真實會員，再檢查角色、資料擁有者及允許的操作；無權限就拒絕。 |
| 如何將前端新增的待辦存入資料庫？ | addTodo() 驗證文字，POST /todos 傳送 title 與必要的 user_id。Flask 驗證 Token、資料格式、擁有者權限，以參數化 INSERT 寫入 SQLite 並提交交易。回傳 201 後，前端重新 GET 列表。 |
| API 失敗時如何避免畫面與資料庫不同？ | 不先修改正式列表資料，勾選時先復原 Checkbox，等待 API 成功後重新查詢。若被拒絕則保留原狀並提示；若寫入成功但讀取失敗，提示重新整理；若網路逾時則需重新查詢確認是否已寫入。 |

## 13. 建議閱讀順序與自行練習

| 次序 | 閱讀內容 | 自行練習 |
|---|---|---|
| 1 | data、computed、v-if、busy | 代入不同 page 及角色，預測畫面 |
| 2 | Axios、解構賦值、Token | F12 Network 觀察 login 的 Body、回應與後續 Headers |
| 3 | isOwner、canEdit | 用 Console 代入三種會員 ID，判斷 true/false |
| 4 | addTodo、toggleTodo、todoAction | 追蹤一次 POST／PATCH 到 SQLite，再 GET 列表 |
| 5 | 表單驗證與會員管理 | 修改欄位，觀察 Blur 時機及帳號檢查請求 |
| 6 | 錯誤處理 | 本機停止 Flask，觀察勾選框是否復原、busy 是否解除 |

重點不是背下所有方法，而是能從一個按鈕追蹤：HTML 事件 → Vue 方法 → Axios → Flask 權限與驗證 → SQLite → API 回應 → Vue 畫面更新。

本筆記依可取得的原始碼整理，未重新執行瀏覽器或雲端整合測試；教學用假資料與精簡片段不可直接當成完整替換程式。
