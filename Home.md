Welcome to the MyPlayer wiki!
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