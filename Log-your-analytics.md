# @Analytics
With [@Analytics](https://github.com/Winfooz/WinAnalytics/blob/master/annotations/src/main/java/com/winfooz/winanalytics/annotations/Analytics.kt) annotation you be able to log your events by annotate your fields with this annotation and add one or more events to same field.

```kotlin
@Analytics(Event("Login"))
val age: Int
```

For support multiple events on same field you may add multiple `@Event` to same `@Analytics`

```kotlin
@Analytics(
    Event("Login"),
    Event("Register"),
    Event("Logout")
)
val age: Int
```

### Full example
```kotlin
data class User(
        @Analytics(
                Event("Login"),
                Event("Logout")
        )
        val name: String,

        @Analytics(Event("Logout"))
        val email: String,

        @Analytics(Event("Login"))
        val phone: String,

        @Analytics(
                Event("Login"),
                Event("Logout")
        )
        val age: Int,

        @AnalyticsEmbedded
        val address: Address?
)
```
Now you able to use analytics like this

```kotlin
Analytics.getInstance(context).userAnalytics.loginEvent(User())
```
No reflection here, all code is auto generated