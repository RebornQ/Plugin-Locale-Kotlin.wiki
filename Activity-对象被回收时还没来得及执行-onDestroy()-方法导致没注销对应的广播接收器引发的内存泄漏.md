这种情况常见于内存低的时候`Activity`被强制回收，不走`onDestroy()`方法导致的。

遇到这种情况的朋友请自行判断内存低即将回收`Activity`的地方（`onTrimMemory()`?），

然后手动调用以下代码注销广播接收器：
```java
BroadcastReceiverManager.unregisterBroadcastReceiver(activity)
```