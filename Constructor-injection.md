to inject in the constructor you need to use the `param()` function 
and if you are trying to inject a named dependency you can pass the name to the param function param("name")

```kotlin
        factory{
            constructor { Name(param("first"), param()) }
        }
```