### 参考
+ https://learn.microsoft.com/ja-jp/cpp/atl/reference/debugging-and-error-reporting-global-functions?view=msvc-170
+ 

### デバッグとグローバル関数によるエラー報告
| 関数名 | 用途 | 必要モジュール |
| :-- | :-- | :-- |
| AtlHresultFromLastError() | Win32の::GetLastError()のエラーコードをHRESULT形式で出力 | #include <atlcomcli.h> |
| AtlHresultFromWin32(DWORD error) | 既存のWin32エラーコードをHRESULTに変換 | #include <atlcomcli.h> |
| AtlReportError(~) たくさんあるので後述 | IErrorInfoインターフェイスを設定してオブジェクトのクライアントにエラー情報を提供. | #include <atlcom.h> |
| AtlThrow(HRESULT hr) | HRESULT ステータス コードに基づいてエラーを通知 | #include <atldef.h> |
| AtlThrowLastWin32() | Windowsの::GetLastError関数の結果に基づいてエラーを通知 | #include <atldef.h> |

### AtlReportErrorの種類
```
HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    LPCOLESTR lpszDesc,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0);

HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    LPCOLESTR lpszDesc,
    DWORD dwHelpID,
    LPCOLESTR lpszHelpFile,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0);

HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    LPCSTR lpszDesc,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0);

HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    LPCSTR lpszDesc,
    DWORD dwHelpID,
    LPCSTR lpszHelpFile,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0);

HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    UINT nID,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0,
    HINSTANCE hInst = _AtlBaseModule.GetResourceInstance());

HRESULT WINAPI AtlReportError(
    const CLSID& clsid,
    UINT nID,
    DWORD dwHelpID,
    LPCOLESTR lpszHelpFile,
    const IID& iid = GUID_NULL,
    HRESULT hRes = 0,
    HINSTANCE hInst = _AtlBaseModule.GetResourceInstance());
```

