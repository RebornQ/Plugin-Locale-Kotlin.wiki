Welcome to the Plugin-Locale-Kotlin wiki!

# 注意事项
## `SharePreferences`中`language`字段的`value`与 App 语言的对应关系

对应关系如下：
<details>
<summary>V1.0.10+</summary>

新版本兼容获取旧版本的值，但是设置的时候会重新`set`新的值，放心，**绝对平稳过渡**。

新版本对应关系需要自己定义（**必须做这一步！！！**），这样就**可以自己定义支持什么语言**了，举例：
```java
private fun getLocale(which : String): Locale {
    return when (which) {
        "0" -> Locale.ROOT  // 跟随系统
        "1" -> Locale.ENGLISH
        "2" -> Locale.SIMPLIFIED_CHINESE
        "3" -> Locale.TRADITIONAL_CHINESE
        else -> Locale.SIMPLIFIED_CHINESE
    }
}
```

然后再一句代码调用切换语言：

```java
// 应用切换的语言
LocaleHelper.getInstance()
    .language(getLocale(which.toString()))
    .apply(this)
```

> 说明：通常，`which`为语言列表的第几项。当然，你也可以不定义`0/1/2/3`，你可以定义`auto/en/zh_cn/zh_tw`。**注意：若要做`跟随系统`，此项对应关系的`value`必须为`Locale.ROOT`**

</details>


# 更多用法

<details>
<summary>自定义切换语言后刷新界面的方式</summary>

## 自定义切换语言后刷新界面的方式

### 初始化
```java
LocalePlugin.init(this, { 刷新界面的方式 })
```

首先，下面是几个初始化刷新界面方式的常量：
```java
LocaleConstant.RESTART_TO_LAUNCHER_ACTIVITY -> 重启到主页（非重启 App ）
LocaleConstant.RECREATE_CURRENT_ACTIVITY -> 重启已经打开的 Activity
LocaleConstant.CUSTOM_WAY_TO_UPDATE_INTERFACE -> 自己实现刷新界面的方式
```

### LocaleConstant.RESTART_TO_LAUNCHER_ACTIVITY
该方式会清空栈中所有`Activity`并重启到`LauncherActivity`

若`{ 刷新界面的方式 }`选择了第一种`LocaleConstant.RESTART_TO_LAUNCHER_ACTIVITY`，请使用下面的方式：
    
    ```java
    // 应用切换的语言
    val intent = Intent(this, TargetActivity::class.java)
    LocaleHelper.getInstance()
        .language(getLocale(which.toString()))
        .apply(this, intent)
    ```


### LocaleConstant.RECREATE_CURRENT_ACTIVITY
该方式会重新创建当前`Activity`，***默认是这种方式，可不填写***。

> **此方式可能会因为内存低无法注销广播接收器而导致内存泄漏，解决方法请查看👉[常见问题](https://github.com/RebornQ/Plugin-Locale-Kotlin/wiki/Activity-%E5%AF%B9%E8%B1%A1%E8%A2%AB%E5%9B%9E%E6%94%B6%E6%97%B6%E8%BF%98%E6%B2%A1%E6%9D%A5%E5%BE%97%E5%8F%8A%E6%89%A7%E8%A1%8C-onDestroy()-%E6%96%B9%E6%B3%95%E5%AF%BC%E8%87%B4%E6%B2%A1%E6%B3%A8%E9%94%80%E5%AF%B9%E5%BA%94%E7%9A%84%E5%B9%BF%E6%92%AD%E6%8E%A5%E6%94%B6%E5%99%A8%E5%BC%95%E5%8F%91%E7%9A%84%E5%86%85%E5%AD%98%E6%B3%84%E6%BC%8F)**


### LocaleConstant.CUSTOM_WAY_TO_UPDATE_INTERFACE

该方式可自己实现自定义刷新界面方式，需要使用前先在`Application`初始化插件：
```java
LocalePlugin.init(this, LocaleConstant.CUSTOM_WAY_TO_UPDATE_INTERFACE)
```

初始化过后，在切换语言的界面实现`ActivityHelper.OnUpdateInterfaceListener`接口、设置监听器，然后在接口方法体内写自己想要实现的刷新界面逻辑，如：
```java
class SettingActivity : AppCompatActivity(), ActivityHelper.OnUpdateInterfaceListener {

    @SuppressLint("StringFormatInvalid")
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_settings)
        ...
        // 设置监听器
        ActivityHelper.getInstance().setOnUpdateInterfaceListener(this)
    }

    override fun updateInterface(context: Context, intent: Intent?) {
        // TODO: To write your way to update interface
        Toast.makeText(context, intent?.getStringExtra("Test"), Toast.LENGTH_LONG).show()
    }
}
```

然后在切换语言的时候调用：
```java
// 应用切换的语言
LocaleHelper.getInstance()
    .language(which.toString())
    .apply(this@SettingActivity, intent, ActivityUtil)
```

举例：
```java
val intent = Intent(this, MainActivity::class.java)
intent.putExtra("Test", getString(R.string.activity_custom_refresh_way_test))
LocaleHelper.getInstance()
    .language(which.toString())
    .apply(this@SettingActivity, intent, ActivityUtil)
```

</details>

# 常见问题
## 切换语言失效原因及解决方法

<details>
<summary>AndroidX AppCompat 库 1.1.0-alpha03 以上版本导致的 Locale 被一个新的 Configuration 对象覆盖掉</summary>

### AndroidX AppCompat 库 1.1.0-alpha03 以上版本导致的 Locale 被一个新的 Configuration 对象覆盖掉
仅写出解决方法，本demo经测试无法复现问题

在`Activity`中加入以下代码即可：
```java
// 防止 Locale 被一个新的 Configuration 对象覆盖掉（AndroidX AppCompat 库 1.1.0-alpha03 以上版本）
override fun applyOverrideConfiguration(overrideConfiguration: Configuration?) {
    overrideConfiguration?.setLocale(LocaleHelper.getInstance().getSetLocale())
    super.applyOverrideConfiguration(overrideConfiguration)
}
```

</details>

## 内存泄漏原因及解决方法

<details>
<summary>Activity 对象被回收时还没来得及执行 onDestroy() 方法导致没注销对应的广播接收器引发的内存泄漏</summary>

### Activity 对象被回收时还没来得及执行 onDestroy() 方法导致没注销对应的广播接收器引发的内存泄漏

这种情况常见于内存低的时候`Activity`被强制回收，不走`onDestroy()`方法导致的。

遇到这种情况的朋友请自行判断内存低即将回收`Activity`的地方（`onTrimMemory()`?），

然后手动调用以下代码注销广播接收器：
```java
BroadcastReceiverManager.unregisterBroadcastReceiver(activity)
```

</details>