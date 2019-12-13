`SharePreferences`中`language`字段的`value`与 App 语言的对应关系如下：

### V1.0.10 之前的版本

```java
"0" -> 跟随系统
"1" -> English
"2" -> 简体中文
"3" -> 繁体中文
```
### V1.0.10+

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