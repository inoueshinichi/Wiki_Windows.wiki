### 参考(公式)
+ 
+ 
+ 


### 参考
+ 
+ 
+ 


### UMS(User Mode Scheduling)
+ アプリケーションがWindowsOSとは別に独自のスレッドスケジューリングを作成するための軽量メカニズム
+ 複数プロセスをグループ化(Job化)してスケジューリングできる
+ ジョブに対する処理は所属するすべてのプロセスに影響する
+ WindowsOSは, 独自アプリケーションに貸し出し可能なスレッドプールを持っている

### スケジューリング対象
+ ジョブ(複数のプロセスから構成)
+ プロセス(複数のスレッドから構成)
+ スレッド(スケジューリングの最小単位)

### 機能一覧
#### OS機能 プロセッサとプロセスグループ(Job)
+ CreateRemoteThreadEx
+ GetActiveProcessorCount
+ GetActiveProcessorGroupCount
+ GetCurrentProccesorNumber
+ GetLogicalProcessorInformationEx
+ GetMaximumProcessorCount
+ GetMaximumProcessorGroupCount
+ GetNumaNodeNumberFromHandle
+ GetNumaProximityNodeEx
+ GetProcessGroupAffinity
+ GetProcessSystemCicleTime
+ GetThreadIdealProcessorEx
+ QueryIdleProcessorCycleTimeEx
+ SetThreadGroupAffinity
+ SetThreadIdealProcessorEx

#### OS機能 スレッドプール
+ QueryThreadpoolStackInformation
+ SetThreadpoolCallbackPersistent
+ SetThreadpoolCallbackPriority
+ SetThreadpoolStackInformation

#### UMS機能
+ CreateUmsCompletionList
+ CreateUmsThreadContext
+ DeleteUmsCompletionList
+ DeleteUmsThreadContext
+ DequeueUmsCompletionListItems
+ EnterUmsSchedulingMode
+ ExecuteUmsThread
+ GetCurrentUmsThread
+ GetNextUmsListItem
+ GetUmsCompletionListEvent
+ QueryUmsThreadInformation
+ SetUmsThreadInformation
+ UmsSchedulerProc
+ UmsThreadYield

#### 構造体(追加)
+ CACHE_RELATIONSHIP
+ GROUP_AFFINITY
+ GROUP_RELATIONSHIP
+ PROCESSOR_GROUP_INFO
+ PROCESSOR_NUMBER
+ PROCESSOR_RELATIONSHIP
+ SYSTEM_LOGICAL_PROCESSOR_INFORMATIONEX
+ UMS_CREATE_THREAD_ATTRIBUTE
+ UMS_SCHEDULER_STARTUP_INFO


