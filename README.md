# Setting Module — 企業級動態配置與無程式碼表單中樞

> **用一句話看懂本系統：**
> 這是一個**「不用改程式、不用重啟系統」**就能在網頁上即時調整系統開關、多國語言、選單順序，甚至自由設計客製化表單的**企業級管理後台與通用配置中心**。

---

## 為什麼需要這個系統？（給業務與管理層）

在傳統系統中，只要想改一個設定（例如：調整按鈕開關、新增一種語言、多加一個表單欄位），往往需要工程師修改程式碼、重新打包、甚至停機重啟系統。

本模組採用 **Function Configurable（功能可配置化）** 理念，將這些變動交還給管理人員直接在網頁上操作：

| 常見情境 | 傳統做法 | 使用本系統之後 |
| :--- | :--- | :--- |
| **調整系統參數或開關** | 工程師改程式 → 測試 → 重新部署重啟 | **後台修改並儲存 → 立即生效（不停機）** |
| **不同客戶/分公司客製化** | 工程師寫一堆 `if/else` 判斷式 | **天然支援多租戶隔離，各租戶設定獨立、互不干擾** |
| **幫客戶加一個表單欄位** | 前後端重新開發、改資料庫欄位 | **打開「動態表單設計器」拖拉新增 → 畫面自動長出來** |
| **調整選單順序或語系** | 改前端程式碼重新上版 | **側邊欄直接滑鼠拖曳排序、一鍵切換與維護多國語系** |

---

## 五大核心功能一覽

進入管理後台後，左側選單提供五大核心管理畫面，滿足不同維度的維運需求：

| 功能模組 | 白話說明（它能做什麼？） | 常見使用場景 |
| :--- | :--- | :--- |
| **功能設定管理** | 集中管理全系統的開關、數值與參數，支援關鍵字與階層式篩選 | 開關特定功能、設定逾時時間、管理系統參數 |
| **元資料字典** | 定義系統有哪些「設定大分類」，避免設定項目雜亂無章 | 建立與管理 `SYSTEM`、`LOCALE`、`MENU` 等分類字典 |
| **系統語系設定** | 管理各租戶支援的語言清單，一鍵設定預設語系或套用切換 | 新增繁中/英文/日文/韓文，保護預設語系不被誤刪 |
| **動態表單設計** | 視覺化表單設計工具，免寫程式即可增減欄位、設定必填與下拉選單 | 依不同租戶需求，自由設計專屬的欄位結構與驗證規則 |
| **租戶畫像資料** | 依據設計好的表單結構自動產生畫面，供管理員查詢與填寫租戶資料 | 維護各租戶的基本資料、授權人數上限與合約到期日 |

> **貼心體驗加值**：
> - **側邊欄拖拉排序**：開啟「切換拖拉排序」即可用滑鼠調整左側選單順序並即時保存。
> - **個人化表格欄位**：每個使用者都能自由勾選表格要顯示或隱藏哪些欄位，系統會自動記住個人偏好。

---

## 文件快速索引（按角色查閱）

本專案的所有概念、操作手冊、資料庫腳本與技術規格皆已整理完畢，請依您的角色直接點選查閱：

### 產品經理 / 業務人員 / 新進成員
* **[Function Configurable 核心概念白皮書](./doc/design/function-configurable-concept.md)** — 最推薦的入門讀物！用生活化案例與對比說明系統核心價值。
* **[專案需求與未來規劃 (BACKLOG)](./doc/BACKLOG.md)** — 查看目前規劃中的擴充功能與待辦藍圖。

### 系統管理員 / 維運人員
* **[系統設定與維度字典手動操作手冊](./doc/guide/manual-setting-configuration-guide.md)** — 一步步教您如何新增分類字典與功能設定。
* **[租戶語系配置維護手冊](./doc/guide/tenant-locale-configuration-guide.md)** — 如何為各租戶新增、切換與保護預設語系。
* **[側邊欄導航選單維護手冊](./doc/guide/sidebar-menu-configuration-guide.md)** — 如何透過設定控制左側選單分組、圖示與排序。
* **資料庫建表與初始化腳本**：
  * [一鍵完整建表與初始化腳本 (`init-all.sql`)](./doc/sql/init-all.sql)
  * [僅建立資料表結構 (`init-schema.sql`)](./doc/sql/init-schema.sql)
  * [僅匯入初始種子資料 (`init-data.sql`)](./doc/sql/init-data.sql)

### 開發工程師 / 系統架構師
* **[系統架構設計總覽 (SD v2.0.0)](./doc/design/setting-architecture-sd.md)** — 權威系統設計文件，涵蓋 Clean Architecture、資料模型、索引與序列圖。
* **[動態表單設計器與租戶頁面架構規格](./doc/design/dynamic-form-designer-architecture.md)** — JSON Schema 驅動動態表單的完整前後端設計。
* **[租戶系統語系架構設計文件](./doc/design/tenant-locale-management-design.md)** — 多租戶語系隔離與預設語系保護機制規格。
* **[表格欄位個人化顯示 (FieldView) 設計文件](./doc/design/table-column-customisation-design.md)** — 個人化欄位偏好儲存（CSV 格式）與前後端整合設計。
* **前後端開發與架構規範**：[後端規範 (`backend/AGENTS.md`)](./.agents/backend/AGENTS.md) ｜ [前端規範 (`frontend/AGENTS.md`)](./.agents/frontend/AGENTS.md) — 團隊開發準則、依賴反轉原則 (DIP) 與元件規範。

---

## 3 步驟快速啟動

### 1. 準備資料庫
確認本機 **MySQL 8.0** 已啟動（或使用 Docker 啟動容器）。後端首次啟動時會自動建立基準字典、預設語系、側邊選單與動態表單範本。

### 2. 啟動後端服務 (`backend`)
```bash
cd backend
mvn spring-boot:run
```
* 後端服務位址：[http://localhost:8080](http://localhost:8080)
* Swagger API 互動式文件：[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

### 3. 啟動前端管理後台 (`frontend`)
```bash
cd frontend
npm install
npm start
```
* 管理後台位址：[http://localhost:4200](http://localhost:4200)

---

## 技術架構與專案結構一覽

| 層級 | 核心技術與架構特色 |
| :--- | :--- |
| **後端 (`backend/`)** | **Spring Boot 4.1.0** · **Java 21** · **Spring Data JPA** · **MySQL 8.0**<br>嚴格遵循 **Clean Architecture (Ports & Adapters)** 與依賴反轉原則 (DIP)，應用層與基礎設施層完全解耦。 |
| **前端 (`frontend/`)** | **Angular 18** · **PrimeNG 18** · **TypeScript**<br>元件化響應式 (RWD) 設計，透過 HTTP Interceptor 自動穿透租戶 (`X-Tenant-Id`) 與使用者 (`X-Username`) 上下文。 |

<details>
<summary>點擊展開專案目錄結構</summary>

```text
setting-module/
├── backend/                  # Spring Boot 後端服務
│   └── src/main/java/com/module/setting/
│       ├── application/      # 應用層（Use Cases、Ports、Commands/Results，零基礎設施依賴）
│       ├── infrastructure/   # 基礎設施層（JPA Entities、Repositories、Adapters）
│       ├── presentation/     # 表現層（REST Controllers、DTO Resources、Context Filter）
│       └── config/           # 系統設定與種子資料初始化器 (SettingDataInitializer)
├── frontend/                 # Angular + PrimeNG 企業級管理後台
│   └── src/app/
│       ├── core/             # 頂部導航列、側邊欄、多租戶/語系/選單全域服務
│       └── features/         # 五大功能頁面（setting, category, locale, dynamic-page, tenant-profile）
├── doc/                      # 完整系統文件（design/ 設計規格、guide/ 操作手冊、sql/ 建表腳本）
├── .agents/                  # 開發與架構規範 (AGENTS.md)
└── README.md                 # 本文件
```

</details>
