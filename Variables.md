### Variables
- As mentioned before everything in Kotlin is an object. There are no basic types like Java, and that makes the language much more homogeneous
- Variables in Kotlin can infer their type and that helps save code. `val` is equivalent to `final` in Java. The value cannot be changed. `var` is used if the value needs to be changed later.
```
val x=20
val y: Double
val z: List<Int> = listOf(1,2,3)
var string = "Hello"
string = "world"
```
- Kotlin is a typed language but declarations look like those in Dynamic languages like javascript. it gets the best of both worlds
- No automatic conversions in Kotlin. The below code will throw an error
```
val x:Int =20
val y:Long = x
```
It has to be written like this `val y:Long = x.toLong()`
- Getting and setting a value of a TextView is done like below
```
  val textView = findViewById<TextView>(R.id.textView)
        textView.text = "Hello Kotlin"
```
## Kotlin's Built-In Types
![Buit-in Types](https://github.com/hennasingh/MyPlayer/blob/master/images/built_in_types.jpg)

## Compile-Time Constants
There are cases where a `val` can return different values. If you want data to be absolutely immutable - to never change - consider a *compile-time constant*

- A compile-time constant must be defined outside of any function, because its value must be assigned at compile-time.
- Compile-time constants must be one of the basic types (String, Int, Double, Float, Long, Short, Byte, Char, Boolean)
`const val MAX_EXPERIENCE: Int =5000`