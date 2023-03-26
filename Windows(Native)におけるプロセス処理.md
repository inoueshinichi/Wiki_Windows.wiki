### 参考(公式)
+ 
+ 

### 参考
+ 
+ 


### Windowsで子プロセスを作る
1. 親プロセスの標準入力(ハンドル)と標準出力(ハンドル)を継承させる.
2. 匿名パイプを使って, 親プロセスの標準入力の`WR`と子プロセス標準入力の`RD`をつなぐ.
3. 同様に, 親プロセスの標準出力の`RD`と子プロセス標準出力の`WR`をつなぐ.
4. 子プロセスの標準入力の`WR`と標準出力の`RD`を閉じる.

### 親プロセスのコード メイン
```
#define NOMAXMIN
#include <windows.h>
#include <tchar.h>
#include <cstdio>
#include <strsafe.h>

#define BUFSIZE 4096

// ハンドル(標準入力と標準出力)
HANDLE g_hChildStd_IN_Rd = NULL;
HANDLE g_hChildStd_IN_Wr = NULL; // 後で閉じる
HANDLE g_hChildStd_OUT_Rd = NULL; // あとで閉じる
HANDLE g_hChildStd_OUT_Wr = NULL;

// ファイルハンドル
HANDLE g_hInputFIle = NULL;

// 関数宣言
void CreateChildProcess();
void WriteToPipe();
void ReadFromPipe();
void ExitError(PTSTR);

// entry point
int _tmain(int argc, TCHAR** argv)
{
  std::printf("Start Parent\n");

  // 子プロセスのセキュリティ設定
  SECURITY_ATTRIBUTES saAttr;
  saAttr.nLength = sizeof(SECURITY_ATTRIBUTES);
  saAttr.bInheritHandle = true;
  saAttr.lpSecurityDescriptor = NULL;
    
  // 子プロセスの標準出力のパイプを作る
  if (!CreatePipe(&g_hChildStd_OUT_Rd, &g_hChildStd_OUT_Wr, &saAttr, 0))
  {
    ExitError(_T("Stdout CreatePipe"));
  }

  // 子プロセスの標準出力の`Rd`を閉じる
  if (!SetHandleInformation(g_hChildStd_OUT_Rd, HANDLE_FLAG_INHERIT, 0))
  {
    ExitError(_T("Stdout SetHandleInformation"));
  }

  // 子プロセスの標準入力のパイプを作る
  if (!CreatePipe(&g_hChildStd_IN_Rd, &g_hChildStd_IN_Wr, &saAttr, 0))
  {
    ExitError(_T("Stdin CreatePipe"));
  }

  // 子プロセスの標準入力の`Wr`を閉じる
  if (!SetHandleInformation(g_hChildStd_IN_Wr, HANDLE_FLAG_INHERIT, 0))
  {
    ExitError(_T("Stdio SetHandleInformation"));
  }

  // 子プロセス作成
  CreateChildProcess();

  if (argc == 1)
  {
    ExitError(_T("Not enough args"));
  }
  
  // ファイル読み込み
  g_hInputFileHandle = CteateFile(
                          argv[1],
                          GENERIC_READ,
                          0,
                          NULL,
                          OPEN_EXISTING,
                          FILE_ATTRIBUTE_READONLY,
                          NULL
                       );

  if (g_hInputFileHandle == INVALID_HANDLE_VALUE)
  {
    ExitError(_T("File Error"));
  }

  // 子プロセスの標準入力に親プロセスから書き込む.
  // 一旦, パイプのバッファ(4096)に溜まる.　非同期. 
  // パイプに書き込む前に子プロセスの起動を待たなくてよい.
  // 親プロセスがパイプにデータをプッシュ前に子プロセスがハイプからデータをポップしようとすると子プロセスは一時停止する.
  // ただし, 4096以上を一気に書き込むとバッファから漏れるデータがあると思う. その場合, 漏れたデータは消失?
  WriteToPipe();

  std::printf("Write to Stdin of child process by push data to Stdout of parent process.\n");

  // 子プロセスからの標準出力から読み出す
  ReadFromPipe();

  return 0;
}
```

  


