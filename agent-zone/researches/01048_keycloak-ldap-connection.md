# Keycloak 是否可以連接 LDAP

## 結論

可以。Keycloak 原生內建 LDAP／Active Directory 的「使用者聯邦」（User Federation）提供者，可讓單一 realm 同時連結多個不同的 LDAP 目錄[^kc-admin]。這是 Keycloak 的核心功能之一，無須安裝第三方擴充套件[^kc-admin]。

```mermaid
flowchart LR
    U[使用者] --> KC[Keycloak 伺服器]
    KC -->|查詢與驗證| LDAP[(LDAP 目錄<br/>AD / RHDS / FreeIPA / OpenLDAP)]
    KC -.->|選擇性匯入或同步| DB[(Keycloak 本機資料庫)]
    KC --> APP[應用程式 / OIDC / SAML]
```

## 支援的目錄伺服器

Keycloak 官方文件明確列出可整合的目錄類型，包括 Microsoft Active Directory（MSAD）、Red Hat Directory Server（RHDS）、FreeIPA／IdM、OpenLDAP、ApacheDS，以及一般相容 LDAP v3 的伺服器[^kc-admin]。在管理主控台新增 LDAP 提供者時，「Vendor」下拉選單會依目錄廠牌建立對應的預設 mapper[^kc-admin]。

## 連線與設定重點

管理主控台的設定路徑為 **User Federation → Add LDAP providers**，主要欄位包含[^kc-admin]：

- **Connection URL**：例如 `ldap://myhost:389`；若要使用 LDAPS，則填 `ldaps://myhost:636`，並須在 Keycloak 端設定信任儲存庫[^kc-admin]。
- **Users DN**：使用者搜尋的基底 DN[^kc-admin]。
- **Vendor**：決定初始建立的預設 mapper[^kc-admin]。
- **Import Users**：決定是否將使用者匯入 Keycloak 本機資料庫[^kc-admin]。
- **Edit Mode**：決定屬性與密碼變更是否回寫 LDAP[^kc-admin]。
- **Sync Registrations**：開啟時，由 Keycloak 建立的註冊使用者會新增至 LDAP[^kc-admin]。
- **Batch Size for Sync**：預設為 1000[^kc-admin]。

### 多伺服器容錯

Connection URL 可設定多個以空白分隔的伺服器網址（例如 `ldap://server1:389 ldap://server2:389`），Keycloak 會依序切換（failover）而非做負載平衡，且所有伺服器必須是同一目錄的複本[^kc-admin]。

## 儲存模式：匯入與不匯入

| 模式 | 行為 |
| :--- | :--- |
| **Import Users 開啟** | 使用者會從 LDAP 匯入 Keycloak 本機資料庫；密碼永遠不會被匯入，驗證一律於 LDAP 伺服器執行。可首次登入／查詢時即時匯入，或透過背景週期性同步[^kc-admin]。 |
| **Import Users 關閉** | 不匯入，直接以 LDAP 伺服器作為共用使用者模型；資源用量較低，但相依本機資料的功能（例如自訂個人資料屬性）無法使用。此模式支援大小寫差異的使用者名稱與電子郵件[^kc-admin]。 |

## 編輯模式與同步

Keycloak 提供三種編輯模式[^kc-admin]：

| 編輯模式 | 說明 |
| :--- | :--- |
| **READ_ONLY** | 不可變更使用者名稱、電子郵件、姓名等已對應的 LDAP 屬性，也不支援密碼更新[^kc-admin]。 |
| **WRITABLE** | 使用者名稱、電子郵件、姓名與密碼的變更會自動同步回 LDAP[^kc-admin]。 |
| **UNSYNCED** | 變更僅儲存在 Keycloak 本機資料庫，需由管理員手動同步回 LDAP；適用於唯讀 LDAP 伺服器[^kc-admin]。 |

同步方面，Keycloak 提供「週期性完整同步」與「週期性變更使用者同步」兩種週期性同步；官方建議首次建立 LDAP 提供者時先執行「Synchronize all users」，之後再設定定期「Changed users sync」[^kc-admin]。

## LDAP Mappers

新增 LDAP 提供者後，Keycloak 會自動建立預設 mapper，用來將 LDAP 屬性與群組對應至 Keycloak 的使用者模型與角色，常見類型包括[^kc-admin]：

- **User Attribute Mapper**：將 LDAP 屬性一對一對應至 Keycloak 使用者屬性[^kc-admin]。
- **FullName Mapper**：將 CN 對應至 `firstName`／`lastName`[^kc-admin]。
- **Hardcoded Attribute Mapper**：固定指定屬性值（如 `enabled`、`emailVerified`）[^kc-admin]。
- **Role Mapper／Hardcoded Role Mapper**：將 LDAP 群組對應至 realm 或 client 角色，或給予所有 LDAP 使用者指定角色[^kc-admin]。
- **Group Mapper**：將 LDAP 群組對應至 Keycloak 群組[^kc-admin]。
- **MSAD User Account Mapper**：對應 Active Directory 的 `userAccountControl` 與 `pwdLastSet` 來判斷帳號狀態[^kc-admin]。
- **Certificate Mapper**：對應 LDAP 中的 X.509 憑證，供 X.509 驗證使用[^kc-admin]。

## 密碼處理與注意事項

- 密碼不會被匯入 Keycloak；驗證一律送往 LDAP 伺服器執行[^kc-admin]。
- Keycloak 傳送給 LDAP 的密碼為明文[^kc-admin]。MSAD、RHDS 與 FreeIPA 預設會雜湊並加鹽密碼；OpenLDAP 除非啟用 LDAPv3 Password Modify Extended Operation（RFC 3062），否則密碼以明文儲存[^kc-admin]。
- 排錯時可將 logger `org.keycloak.storage.ldap` 的日誌層級調至 TRACE，以檢視所有 LDAP 查詢與參數[^kc-admin]。

## 專案狀態

Keycloak 為開源專案，GitHub 儲存庫目前約有 3.85 萬顆星，最新版本為 26.8.4，官方伺服器管理指南之對應版本亦為 26.8.4[^kc-gh][^kc-release]。

## 參考文獻

[^kc-admin]: Keycloak. (2026). *Server Administration Guide* (Version 26.8.4) [Computer software documentation]. https://www.keycloak.org/docs/latest/server_admin/

[^kc-gh]: Keycloak. (n.d.). *keycloak/keycloak* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/keycloak/keycloak

[^kc-release]: Keycloak. (n.d.). *Releases* [Computer software]. GitHub. Retrieved 2026-12-21, from https://github.com/keycloak/keycloak/releases
