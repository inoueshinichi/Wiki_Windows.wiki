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


### Windowsのイベントキュー構造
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




+ 同期関数の場合, 処理中にQueueに届いたメッセージは下記の関数を用いて直接プロシージャに転送する.  
1. SendMessage()
2. SendMessageCallback()
3. SendMessageTimeout()
4. SendNotifyMessage()
+ WindowsOSは, hWndとThreadIDのマッピング情報をカーネル側で管理している.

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


