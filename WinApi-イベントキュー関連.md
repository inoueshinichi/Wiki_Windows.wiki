### 参考
+ SendMessage https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-sendmessage
+ PeekMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-peekmessagea
+ GetMessage https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-getmessage
+ GetQueueStatus https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-getqueuestatus
+ GetInputState https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-getinputstate
+ PostMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-postmessagea
+ PostThreadMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-postthreadmessagea
+ PostQuitMessage https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-postquitmessage
+ DispatchMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-postthreadmessagea
+ IsDialogMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-isdialogmessagea
+ TranslateMessage https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-translatemessage
+ TranslateAcceleratorA https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-translateacceleratora
+ LoadAccelerators https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-loadacceleratorsa
+ CreateAcceleratorTable https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-createacceleratortablea
+ DialogBoxParamA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-dialogboxparama
+ DialogBoxIndirectParamA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-dialogboxindirectparama
+ CreateDialogParamA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-createdialogparama
+ CreateDialogIndirectParamA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-createdialogindirectparama
+ SetFocus https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-setfocus

# Windowsのイベントキュー構造
```
                     OS
---------------------------------------------
                    App

             Global Msg Queue
             ----------------
             |◆△○×□...
             ----------------
       | Global(Process) Procedure |
                    
 ------ Thread1 ------  ------ Thread2 ------
 |  Msg Queue        |  |  Msg Queue        |
 |  -------------    |  |  -------------    |
 |  |◆△○×□...        |  |  |◆△○×□...        |
 |  -------------    |  |  -------------    |
 |                   |  |                   |
 |   Dispatcher      |  |   Dispatcher      |
 |   WindowProcedure |  |   WindowProcedure |
 |   DialogProcedure |  |   DialogProcedure |
 |   EventLoop       |  |   EventLoop       |
 |                   |  |                   |
 |   □hWnd           |  |   □hWnd           |
 |   △hWnd           |  |   △hWnd           |
 |   ○hWnd           |  |   ○hWnd           |
 |    .              |  |    .              |
 |    .              |  |    .              |
 ---------------------  ---------------------

```
+ イベント駆動型構造
+ 上記は,MultiThreadApartment(MTA)(本当のMTAは,スレッドプールを用意して一連のイベント駆動構造を空きスレッドに割り当てる)
+ Dispatcherは, GlobalProcedure(メインスレッド)から開始して, 各スレッドProcedureに処理を振り分ける.
+ 各スレッドEventQueueにはスレッドProcedureが処理を完了する前に,どんどんMessageが溜まっていく.
+ ThreadMsgQueueとGlobalMsgQueueの2種類が存在する.


### イベント駆動に関するWinAPI関数
| 関数名 | 同期/非同期 | 内容 |
| :-- | :-- | :-- |
| SendMessage | 同期 | 直接GlobalProcedureにメッセージを送る. |
| PeekMessage | 非同期 | 所属するThreadMsgQueueにあるメッセージを覗き見る. |
| GetMessage | 同期 | 所属するThreadMsgQueueにあるメッセージを取得する. |
| GetQueueStatus | 同期 | 所属するThreadMsgQueueにあるメッセージの種類を取得する. |
| GetInputState | 同期 | 所属するThreadMsgQueueにキーボードorマウスのメッセージが含まれているか確認する. |
| PostMessage | 非同期 | 所属するThreadMsgQueueにメッセージを投稿する. |
| PostThreadMessageA | 非同期 | 特定のThreadMsgQueueにメッセージを投稿する. |
| PostQuitMessage | 非同期 | 所属するThreadMsgQueueにWM_QUITを投稿して, 所属スレッドの終了を要求する. 通常, WM_DESTROYの応答に使用する. |
| DispatchMessageA | 同期 | 所属するThreadProcedureにメッセージを振り分ける. |
| IsDialogMessageA | 同期 | メッセージがダイアログ宛か否かを確認する. ダイアログ宛の場合, DialogProcedureにメッセージを振り分ける. |
| TranslateMessage | 同期 | キーボード入力(仮想キーメッセージ)を文字メッセージに変換して, 所属するThreadMsgQueueに文字メッセージ(WM_CHAR)を投稿する. |
| TranslateAcceleratorA | 同期 | メニューコマンドのアクセラレータキーを処理する. |



+ WindowsOSは, hWndとThreadIDのマッピング情報をカーネル側で管理している.
+ 同期関数の場合, 処理中にQueueに届いたメッセージは下記の関数を用いて直接プロシージャに転送する.  
1. SendMessage()
2. SendMessageCallback()
3. SendMessageTimeout()
4. SendNotifyMessage()


### SendMessage関数
別スレッドから送信された可能性のあるメッセージを処理する前に  
GlobalProcedureで`InSendMessage()`を呼び出す必要がある.  
`InSendMessage()`がTrueを返す場合, GlobalProcedureは,  
各ThreadProcedureに処理を渡す前に, `ReplyMessage()`を呼び出す必要がある.  
```
case WM_USER+5:
{
  if (InSendMessage())
  {
    ReplyMessage(TRUE);
  }
}
```

### IsDialogMessage関数
+ 本来はモードレスダイアログを対象としていたが,現在はコントロールを含む任意のウィンドウに使用できる.
+ WM_GETDLGCODEをダイアログProcedureに振り分けて処理する必要のあるコントロールを選択する.
+ DM_GETDEFIDとDM_SETDEFIDを任意のウィンドウに送信できるが, winuser.hでWM_USERとWM_USER+1のエイリアスになっているため使用禁止.

### TranslateMessage関数
+ 通常, メインのEventLoop内で呼び出す.
+ キーボードドライバによってASCII文字にマッピングされたキーに対してのみWM_CHARメッセージを生成する.
+ WM_KEYUPとWM_KEYDOWNの組合せは, WM_CHARまたはWM_DEADCHARを生成する.
+ WM_SYSKEYUPとWM_SYSKEYDOWNの組合せは, WM_SYSCHARまたはWM_SYSDEADCHARを生成する.
+ アプリが他の目的で仮想キーメッセージを処理する場合は、TranslateMessageを呼び出すべきではない. (e.g. TranslateAccelerator関数がゼロ以外の値を返す場合)

### TranslateAcceleratorA関数
+ 指定されたアクセラレータテーブルにキーエントリーが存在する場合, WM_KEYDOWNまたはWM_SYSKEYDOWNをWM_COMMANDまたはWM_SYSCOMMANDに変換する.
+ 変換したメッセージは, 直接GlobalProcedureに送信される.
+ アクセラレータテーブルは, `LoadAccereleratorsA関数`で読み込み. または, `CreateAcceleratorTableA関数`で作成したものを指定する.



# DialogProcedure
+ Procedureには, WindowProcedureとDialogProcedureの2種類がある.
+ WindowProcedureは, デフォルト処理の場合, DefWindowProc()を呼び出す.
+ DialogProcedureは, デフォルト処理の場合, TRUEを返す.(DefWindowProc()は呼び出さない)
+ DialogProcedureは, `WM_INITDIALOG`と`WM_COMMAND`の2種類を処理するだけでよい.
+ WindowsOSは, ダイアログ生成時にWM_CREATEを投稿しない. かわりに`WM_INITDIALOG`をMsgQueueに投稿する.

### Dialogの作成方法
+ アプリ側が下記のいずれかでダイアログを生成する場合, WM_INITDIALOGにおけるMSG構造体のLParam変数は自由に使える. 通常, オブジェクトポインタ`this`を格納する.
1. DialogBoxParam() リソースファイルのダイアログテンプレートからモーダルダイアログの作成 (Create from Disk)
2. DialogBoxIndirectParam() インメモリのダイアログテンプレートからモーダルダイアログの作成 (Create from Memory)
3. CreateDialogParam() リソースファイルのダイアログテンプレートからモードレスダイアログの作成 (Create from Disk)
4. CreateDialogIndirectParam() インメモリのダイアログテンプレートからモードレスダイアログの作成 (Create from Memory)

### DialogProcedureにおける入力フォーカスの指定
+ WM_INITDIALOGから戻る前に入力フォーカスを指定したコントロールに割り当てるか否かを判断する必要がある.
+ DialogProcedureが`TRUE`を返す場合, WindowsOSは`wParam`に入っている`hWnd`のコントロールに自動フォーカスする.
+ フォーカス変更を行いたい場合, `SetFocus()関数`でコントロールを指定する.
+ `SetFocus()関数`で特定のコントロールにフォーカスする場合, DialogProcedureは`FALSE`を返すようにする.

### DialogProcedureのWM_COMMAND処理
+ ダイアログ(コントロール)は, ユーザーがアクションを起こすとDialogProcedureに(IsDialogMessage関数を経由して)WM_COMMANDを送信できる.
+ コントロール関係のメッセージの場合, wParamの上位バイトに通知コード, 下位バイトに制御識別子が格納されている.
+ lParamには, コントロールのhWndが格納される.
+ ユーザがダイアログの閉じるボタンを押した場合, ウィンドウの閉じるボタンを押した挙動と異なり, wParamに`IDCANCEL`を格納したWM_COMMANDが送信される.




