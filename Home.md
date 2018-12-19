## About Kotlin
- Everything in Kotlin is public by default, no need to add the keyword.
- Extends in Java is equivalent to colon `:` in Kotlin.
- Semi-colon at the end of the code is not needed in Kotlin
- Variable Type is put after the variable name ` saveInstance : Bundle` or when `saveInstance : Bundle?` ? indicates null availability.
- Functions are written as 
```
private fun myFunction(myInt: Int) {
}
```
- Functions in Kotlin always return something, The returned value is written after the `:` like this
```
fun myToast(message: String) : String {
Toast.makeText(this, message, Toast.LENGTH_LONG).show()
}
```
- Everything in Kotlin is an object. The Java void does not exist in Kotlin. If there is nothing to return you write `Unit` as a returned value. Unit would represent Java void.
- There are two ways of writing function in Kotlin. The 2nd way is much more compact and easy to read. The return value is deferred from the expression and need not written explicitly.
1.
```
fun getInt(int: Int): Int {
return 2* int
}
```
2.
```
fun getInt(int:Int) = 2*int
```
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

