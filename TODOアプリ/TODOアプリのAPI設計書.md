# TODOアプリ API 設計書 v1.1

- 作成者：Your Name  
- 最終更新日：2025-06-27  

---

## 1. サービス概要

このアプリは、タスクの登録・編集・削除と、完了タスクの管理を行うシンプルなTODOサービスである。  
FastAPIによるAPIサーバを通じて、タスク本体（Taskモデル）と完了状態（Doneモデル）を分離して記録・管理する。

---

## 2. 利用環境

| 環境 | URL | 備考 |
|------|-----|------|
| 開発 | `http://localhost:8000` | 開発用 |
| 本番 | `https://todo.example.com` | デプロイ環境（仮） |

- FastAPI 0.111.x / Python 3.12  
- OpenAPI (Swagger UI) 有効

---

## 3. 共通仕様

- データ形式：JSON  
- エンコーディング：UTF-8  
- タイムゾーン：Asia/Tokyo  
- エラーレスポンス形式：
```json
{
  "detail": "エラーメッセージ"
}
```

---

## 4. データモデル（Pydantic）

### ✅ Task スキーマ

| フィールド名 | 型 | 必須 | 説明 |
|--------------|----|------|------|
| id | int | ○ | タスクID |
| title | str | ○ | タスクの内容（説明） |

---

### ✅ Done スキーマ

| フィールド名 | 型 | 必須 | 説明 |
|--------------|----|------|------|
| task_id | int | ○ | 完了済みタスクのID |

---

## 5. モデル定義（SQLAlchemy）

```python
class Task(Base):
    __tablename__ = "tasks"
    id = Column(Integer, primary_key=True)
    title = Column(String)

class Done(Base):
    __tablename__ = "dones"
    task_id = Column(Integer, ForeignKey("tasks.id"), primary_key=True)
```

---

## 6. エンドポイント一覧

| メソッド | パス | 概要 | 所属Router |
|----------|------|------|-------------|
| GET | `/tasks` | タスク一覧取得 | `task.py` |
| POST | `/tasks` | 新しいタスクを追加 | `task.py` |
| PUT | `/tasks/{task_id}` | タイトル更新 | `task.py` |
| DELETE | `/tasks/{task_id}` | タスク削除 | `task.py` |
| PUT | `/tasks/{task_id}/done` | 完了フラグをON | `done.py` |
| DELETE | `/tasks/{task_id}/done` | 完了フラグをOFF | `done.py` |

---

## 7. エンドポイント詳細

### 7.1 GET `/tasks`

- 概要：登録されたすべてのタスクとその完了状態を取得  
- レスポンス例：
```json
[
  { "id": 1, "title": "牛乳を買う", "done": false },
  { "id": 2, "title": "レポート提出", "done": true }
]
```

---

### 7.2 POST `/tasks`

- 概要：新しいタスクを登録  
- リクエスト Body：
```json
{ "title": "掃除をする" }
```
- レスポンス例：
```json
{ "id": 3, "title": "掃除をする" }
```

---

### 7.3 PUT `/tasks/{task_id}`

- 概要：タスクのタイトルを変更  
- リクエスト Body：
```json
{ "title": "タイトル変更後" }
```
- レスポンス例：
```json
{ "id": 3, "title": "タイトル変更後" }
```

---

### 7.4 DELETE `/tasks/{task_id}`

- 概要：指定タスクを削除（完了状態も削除）  
- レスポンス：204 No Content

---

### 7.5 PUT `/tasks/{task_id}/done`

- 概要：指定タスクを完了状態にする（DoneモデルにIDを追加）  
- レスポンス例：
```json
{ "task_id": 3 }
```

---

### 7.6 DELETE `/tasks/{task_id}/done`

- 概要：指定タスクの完了状態を取り消す（Doneモデルから削除）  
- レスポンス：204 No Content

---

## 8. ディレクトリ構成（FastAPI）

```
kadai07/
├── api/
│   ├── cruds/
│   │   └── task.py
│   ├── models/
│   │   └── task.py
│   ├── routers/
│   │   ├── task.py
│   │   └── done.py
│   └── schemas/
│       ├── task.py
│       └── done.py
└── frontapp/
    ├── index.html
    ├── app.js
    └── style.css
```

---

## 9. 更新履歴

| 日付 | バージョン | 担当 | 変更点 |
|------|------------|------|--------|
| 2025-06-27 | v1.1 | Your Name | Doneモデル対応バージョン |
