### 参考
+ https://learn.microsoft.com/ja-jp/windows/win32/learnwin32/error-handling-in-com
+ https://learn.microsoft.com/ja-jp/cpp/windows/attributes/attribute-programming-faq?view=msvc-170  


### Windows ATL(COM) Error (HRESULT)
#include <atlbase.h>  
| 名前 | 値 | 説明 |
| :-- | :-- | :-- |
| S_OK | 0x00000000 | 成功 |
| E_UNEXPECTED | 0x8000FFFF | 予期しないエラー |
| E_NOTIMPL | 0x80004001 | 未実装 |
| E_OUTOFMEMORY | 0x8007000E | メモリ割り当ての失敗 |
| E_INVALIDARG | 0x80070057 | 1 つ以上の引数が無効 |
| E_NOINTERFACE | 0x80004002 | インターフェースの未実装 |
| E_POINTER | 0x80004003 | 無効なポインタ |
| E_HANDLE | 0x80070006 | 無効なハンドル |
| E_ABORT | 0x80004004 | 中止 |
| E_FAIL | 0x80004005 | 不特定のエラー |
| E_ACCESSDENIED | 0x80070005 | アクセス拒否エラー |

