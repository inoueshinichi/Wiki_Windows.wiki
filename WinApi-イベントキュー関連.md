### 参考
+ SendMessage https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-sendmessage
+ PeekMessageA https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/nf-winuser-peekmessagea
+ 


### Windowsのイベントキュー構造
```
                    OS
-------------------------------------------
                    App
 ----- Thread1 -----  ----- Thread2 -----
 |  Msg Queue      |  |  Msg Queue      |
 |  -------------  |  |  -------------  |
 |  |◆△○×□...      |  |  |◆△○×□...      |
 |  -------------  |  |  -------------  |
 |                 |  |                 |
 |   Dispatcher    |  |   Dispatcher    |
 |   Proceduer     |  |   Proceduer     |
 |   EventLoop     |  |   EventLoop     |
 |                 |  |                 |
 |   □hWnd         |  |   □hWnd         |
 |   △hWnd         |  |   △hWnd         |
 |   ○hWnd         |  |   ○hWnd         |
 |    .            |  |    .            |
 |    .            |  |    .            |
 -------------------  -------------------

      | Grobal(Process) Procedure |
```
+ イベント駆動型構造
+ 上記は,MultiThreadApartment(MTA)(本当のMTAは,スレッドプールを用意して一連のイベント駆動構造を開いているスレッドに割り当てる)
+ 各スレッドEventQueueにはスレッドProcedureが処理を完了する前に,どんどんMessageが溜まっていく.


### イベント駆動に関するWinAPI関数
| 関数名 | 同期/非同期 | 内容 |
| :-- | :-- | :-- |
| SendMessage | 同期 | 直接GlobalProcedureにメッセージを送る. |
| PeekMessage | 非同期 | ThreadMsgQueueにあるメッセージを覗き見る. |
 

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

### PeekMessageA関数
ThreadMsgQueueを覗き見ている間に到着するメッセージは  
下記の関数を用いて直接プロシージャに転送する.  
+ SendMessage()
+ SendMessageCallback()
+ SendMessageTimeout()
+ SendNotifyMessage()


