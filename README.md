# Shinsou Plugin Example

這是一個**教學範例專案**，示範如何建立並發佈自己的 Shinsou X 套件庫：從未簽章的原始檔、測試、本地開發者模式試用，
到以發佈者金鑰經 GitHub Actions 自動簽章。你可以直接 fork 這個儲存庫，換成自己的金鑰與網址後使用。

本庫只有三個精簡套件，用來展示套件格式的不同面向；它們都不是日常使用的來源（見下方說明）。

## 發佈者指紋

使用者在 Shinsou X 加入此儲存庫時，請核對發佈者指紋：

- 顯示指紋：`A3E9 1699 D2CA E49B 0F04 8933 341D 0536`
- 完整指紋：`sha256:o-kWmdLK5JsPBIkzNB0FNsomhKpPqWB5QunWv2O137o`

> 你 fork 後換成自己的金鑰，指紋也會不同，請把這段改成你自己的指紋。

## 目錄配置

```text
.
├── src/                          唯一要編輯的地方：未簽章的原始檔
│   ├── index.json                v2 套件索引（contractVersion: 2），綁定每個腳本的 sha256 / byteSize
│   ├── repo.json                 儲存庫資訊（名稱、短名、網站、發佈者指紋）
│   ├── plugins/                  執行腳本（每個套件一個 .js）
│   ├── sidecars/                 sidecar：權限、內容型別、SourceKey 與 system-event 宣告
│   └── .shinsou/state.json       簽章序號與撤回清單；必須一起提交
├── test/v2-migration-smoke.js    索引／腳本／sidecar 一致性檢查
├── skills/shinsou-extension-creator/   協助撰寫套件的 skill
├── .github/workflows/sign.yml    自動簽章 workflow
├── SECURITY.md
└── LICENSE
```

簽章後 App 實際讀取的檔案（根目錄的 `repo.json`、`index.json`、`plugins/`、`sidecars/`、`publisher-revocations.json`）
**由 GitHub Actions 自動產生並提交**，所以剛建立的儲存庫根目錄沒有這些檔案，這是正常的；請勿手動修改。

## 三個範例套件

| 套件 | 示範重點 |
| --- | --- |
| `all.mangadex` | **真實漫畫來源**的完整寫法：呼叫公開 REST API、`requestOrigins`／`contentOrigins`／`contentHostSuffixes` 等網域宣告、排序與包含／排除篩選（`getFilterList`）、搜尋、作品詳情、章節列表、`getPageList` 圖片頁。僅需 `EXECUTE_SCRIPT`、`NETWORK` 權限。 |
| `example.login` | **登入 API 參考**：`supportsLogin`、`login` / `logout`、Cookie、偏好設定與憑證存取的寫法，對應 `LOGIN`、`COOKIE_STORAGE`、`CREDENTIAL_ACCESS` 權限。標示 `referenceOnly: true`、`installable: false`，只供閱讀，不提供安裝。 |
| `example.dual` | **小說／漫畫雙來源**：同一個套件 export `example.dual.novel`（`PLAIN_TEXT`，`getChapterText`）與 `example.dual.manga`（`IMAGE_SEQUENCE`，`getPageList`），套件層 `contentType` 為 `both`；展示以來源 ID 精確選擇來源、來源篩選、章節與內容頁格式。完全離線、不發送網路請求，同樣標示為不可安裝的參考範例。 |

## 本地測試

1. 驗證原始檔：

   ```bash
   for t in test/*.js; do node "$t"; done
   ```

   測試只檢查 `src/` 的 v2 索引、腳本 digest／byteSize、sidecar 綁定、權限與來源身分，不會連線到第三方網站。

2. 以靜態伺服器提供 `src/`：

   ```bash
   python3 -m http.server 18081 --directory src
   ```

3. 在 Shinsou X 的「設定 → 套件安全」開啟**開發者模式**，加入：

   ```text
   http://127.0.0.1:18081/index.json
   ```

   區域網路測試時，將 `127.0.0.1` 換成主機的私有 IPv4 位址，並在開發者模式中加入該位址。開發者模式載入的套件標示為
   「開發中」，與正式安裝分開。

## Fork 後換成自己的金鑰與網址

1. **fork** 或複製此儲存庫，並安裝 [shinsou-plugin CLI](https://github.com/aluo96078/shinsou-plugin-cli)。
2. **產生發佈者金鑰**：

   ```bash
   shinsou-plugin keygen --name mykey
   ```

   私鑰存在 `~/.config/shinsou-plugin/keys/mykey.json`（請備份）；指令會印出完整指紋與顯示指紋，請更新本 README 的指紋。
3. **換成你自己的網址**：
   - 修改 `src/repo.json` 的 `name`、`shortName`、`website`（`signingKeyFingerprint` 留空，簽章時由 CLI 填入）。
   - 修改 `src/index.json` 的 `repository.name`。
   - 修改 `.github/workflows/sign.yml` 的 `MIRROR`，改成
     `https://raw.githubusercontent.com/<帳號>/<儲存庫>/refs/heads/<分支>`。簽章會綁定這個網址，發佈後不要再更動。
4. **重置簽章狀態**：`src/.shinsou/state.json` 記錄發佈者身分與各文件的簽章序號。換成自己的金鑰時，請改成空白初始狀態
   （`publisherId`、`currentKey` 為 `null`，`documents` 為 `{}`，`revokedArtifacts` 為 `[]`），或直接刪除這個檔案；
   第一次簽章時 CLI 會自動採用你的金鑰並從序號 1 開始。
5. **設定 Secrets**（儲存庫 Settings → Secrets and variables → Actions）：
   - `SHINSOU_PLUGIN_KEY`：金鑰檔 `~/.config/shinsou-plugin/keys/mykey.json` 的完整內容
   - `SHINSOU_PLUGIN_PASSPHRASE`：金鑰密碼
6. **第一次簽章**：第一次 push 後 workflow 因缺少 Secrets 會失敗；設好兩個 Secrets 後，到 Actions 頁面以
   `workflow_dispatch`（Run workflow）手動觸發一次 `Sign repository`。之後只要 `src/` 有變更推上 `master`，就會自動測試並簽章。
   每週一 workflow 也會檢查撤回清單，剩不到一半效期（30 天）時自動續簽；過期後 App 不再從此發佈者安裝或更新套件。
7. 手動簽署（Actions 無法使用時）：

   ```bash
   shinsou-plugin sign-repo --dir src --out .. --flat --key mykey \
     --mirror https://raw.githubusercontent.com/<帳號>/<儲存庫>/refs/heads/master
   ```

   其餘指令（`init` 建立單一套件專案、`lint`、`serve`、`revoke`、`refresh`、`rotate`、`revoke-key`）請見 CLI 的說明文件。

## 新增或修改套件

修改 `src/plugins/` 的腳本後，必須同步更新 `src/index.json` 與對應 sidecar 的 `sha256`、`byteSize`、`version`、`versionCode`：

```bash
shasum -a 256 src/plugins/<package-id>.js
wc -c < src/plugins/<package-id>.js
```

每個 sidecar 都必須在頂層明確宣告 `"runtime": "legacy-shinsou-adapter-v2"`（緊接在 `"contract": "shinsou"` 之後），
且要與 `src/index.json` 條目的 `runtime` 相同；不可省略，測試會檢查這一點。

再執行 `node test/v2-migration-smoke.js` 確認一致，然後 push。

## skills 的用途

[`skills/shinsou-extension-creator/`](skills/shinsou-extension-creator/SKILL.md) 是一個通用的 AI 助理 skill，
會引導建立 v2 腳本、sidecar、SourceKey、內容型別／權限宣告、digest 綁定與 smoke test；詳細欄位與雙平台範例位於
`references/v2-package-schema.md`。把它放進你的 AI 程式助理的 skills 目錄，就能請助理依此儲存庫的規範新增套件。

## 授權與安全

授權見 [LICENSE](LICENSE)；安全回報方式見 [SECURITY.md](SECURITY.md)。
