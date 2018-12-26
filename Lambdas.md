Lambdas are one of the most powerful tools in Kotlin, as they open up an infinite world of possibilities.

They help reduce the number of characters we write in the code (about 70% compared to Java 7), and also improve readability since instead of having to jump through all the code that does nothing to find the useful one, we just write what really matters.
To define a lambda, on the left-hand side, we mention the input values in parentheses and then an arrow and on right-hand side the returned value
```
sum: (Int, Int) -> Int

  {x,y -> 
     x+y
   }
```
Some more examples using lambda 
```
fun lambdas() {

    val f: (Int, Int) -> Int = { x, y -> x + y} //can be defined in varies ways

    val sum = {a: Int, b: Int -> a + b } //compiler infers the types automatically
    applyOp(2,3,sum)

    val mul = {a: Int, b: Int -> a * b }
    applyOp(2,3, mul)

    applyOp(2,3) {x,y -> x -y}

}

fun applyOp(x: Int, y: Int, f: (Int, Int) -> Int) = f(x, y)
```
### Using Lambda expressions in place of Interface calls
The code without use of lambdas
```
interface Callback {
    fun onCallback(result: String)
}
fun doAsync(x:Int, callback: Callback){
    //Background
    callback.onCallback("Finished")
}
fun testing() {

     doAsync(20, object :Callback {
        override fun onCallback(result: String) {
            print(result)
        }
    })
```
The code with use of Lambdas
```
fun doAsync(x:Int, callback: (String) -> Unit){
    //Background
    callback("Finished")
}

fun testing() {

    doAsync(20){ result -> print(result) }
}
```

### Lambdas + Generics : Apply Function
WWhen we combine the use of generics with lambdas and extension functions, things like the apply function can be achieved.
An example as below:
```
    val textView = TextView(this).apply2 {
         text = "Hello"
         textSize = 20f
      }

    fun <T> T.apply2(f :T.() -> Unit):T {
        this.f()
        return this
    }
```