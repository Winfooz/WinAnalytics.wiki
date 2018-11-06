# @AnalyticsConfiguration
This annotation make you able to config your analytics, like enable, disable and set apis keys by annotate application class with this annotation like this

```kotlin
@AnalyticsConfiguration(AnalyticsClient(type = AnalyticsTypes.FIREBASE))
class MyApplication : Application()
```

Now you able to log your events to Firebase by using [@Analytics](https://github.com/Winfooz/WinAnalytics/blob/master/annotations/src/main/java/com/winfooz/winanalytics/annotations/Analytics.kt) annotation