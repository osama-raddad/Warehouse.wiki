you can inject properties by using the warehouse delegate `inject()` and you can inject named dependencies by adding the annotation `@Named("name")` on the property 

```kotlin
private val name: Name by warehouseX()
```

or 

```kotlin
@Named("name")
private val name: Name by warehouseX()
```