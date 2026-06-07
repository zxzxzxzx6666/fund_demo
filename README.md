# fund_api_demo

## 簡介

fund_api_demo 是一個示範用的 REST API，提供基金相關資料的查詢功能（例如：依價格篩選、列出基金清單）。此專案適合作為教學或開發測試範例，展示後端 API 設計與使用流程。

## 重點功能

- Django（Python）實作的 REST API（可搭配 Django REST Framework）
- 預設使用 SQLite（開發環境用）
- 範例授權機制（示範用 token；請勿在公開環境中使用真實金鑰）

## 技術棧

- Python 3.x
- Django
- Django REST Framework（如有使用）
- SQLite（開發環境）

## 專案目錄（範例）

- fund_demo/
  - manage.py
  - requirements.txt
  - README.md
  - .env.example
  - app_name/
    - models.py
    - views.py
    - serializers.py
    - urls.py
  - fixtures/
    - sample_funds.json

## 快速開始（本機開發）

1. 取得原始碼
   - git clone https://github.com/zxzxzxzx6666/fund_demo.git
2. 建立虛擬環境並安裝依賴
   - python -m venv .venv
   - source .venv/bin/activate  (Windows: .venv\Scripts\activate)
   - pip install -r requirements.txt
3. 建置資料庫並執行遷移
   - python manage.py migrate
4. 匯入範例資料（如果有 fixtures）
   - python manage.py loaddata fixtures/sample_funds.json
5. 啟動開發伺服器
   - python manage.py runserver

> 注意：若專案沒有 requirements.txt、fixtures 或是使用不同啟動方式，請根據專案實際情況調整上述步驟。

## 環境變數範例（.env）

- 在專案根目錄建立 .env（不要把 .env 推到公開 repo）
  - SECRET_KEY=your_django_secret_key
  - DEBUG=True
  - FUND_API_TOKEN=your_test_token

## 安全與注意事項

- 請勿在 README 或原始碼中放入長期有效或真實的金鑰／token。範例 token 僅供測試使用。
- 將 .env 加入 .gitignore，使用環境變數或秘密管理系統儲存憑證。
- 建議新增 requirements.txt 及 .gitignore（含 .env、__pycache__ 等）。

## API 使用說明（範例）

- 授權 Header（範例）
  - Key: Authorization
  - Value: token <YOUR_TOKEN>

1) 取得所有基金清單
- Endpoint: GET /api/v1/funds-list/
- 範例 curl:
  curl -H "Authorization: token <YOUR_TOKEN>" \
       -H "Accept: application/json" \
       "http://127.0.0.1:8000/api/v1/funds-list/"

- 範例回應 (200):
  {
    "count": 2,
    "results": [
      {
        "id": 1,
        "name": "示範基金 A",
        "price": 12.34,
        "currency": "TWD"
      },
      {
        "id": 2,
        "name": "示範基金 B",
        "price": 45.67,
        "currency": "TWD"
      }
    ]
  }

2) 依價格篩選基金（示範）
- Endpoint: GET /api/v1/price-filter/?min=10&max=50
- 範例 curl:
  curl -G -H "Authorization: token <YOUR_TOKEN>" \
       -H "Accept: application/json" \
       --data-urlencode "min=10" \
       --data-urlencode "max=50" \
       "http://127.0.0.1:8000/api/v1/price-filter/"

- 範例回應 (200):
  {
    "count": 1,
    "results": [
      {
        "id": 1,
        "name": "示範基金 A",
        "price": 12.34,
        "currency": "TWD"
      }
    ]
  }

## 測試

- 若有自動化測試，提供執行方式：
  - python manage.py test

## 建議改進項目（優先等級）
1. 高：移除或取代 README 中的實際 token；改為示範文字或說明如何產生測試 token。
2. 中：補上 requirements.txt（pip freeze > requirements.txt）讓其他人能快速安裝依賴。
3. 中：新增 .env.example 檔案示範必要的環境變數。
4. 中：加入 API 文件或 Swagger / OpenAPI（例如使用 drf-yasg 或 drf-spectacular）。
5. 低：補上使用者案例（Use cases）或測試資料載入腳本（fixtures）。

## 貢獻

- 歡迎提出 Issue 或 PR。請在 PR 中描述變更目的與測試方式。

## 授權

- 請在此處填入專案授權條款（例如 MIT License），或新增 LICENSE 檔案。

## 聯絡

- 若需協助請在 Issues 留言或直接聯絡專案維護者。
