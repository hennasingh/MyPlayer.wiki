Classes in Kotlin
- We don't need everything to be inside the class in Kotlin, we can create a separate file, add variables and functions and call them in our activity
- Classes are closed by default, you cannot extend them. To inherit from a class, we have to use the reserved word `open`
```
open class Person (name: String, age: Int) 
class Developer(name:String) : Person(name, 20)

fun test(){
    val person = Person("John", 30) // does not need a new keyword
}
```
- abstract class is open by default because it has to be extended. The class above is defined in one line along with the constructor parameters and Developer class here extends Person class. 

### Properties
Properties in Kotlin are equivalent to a field + getter +setter in java and are more powerful.

1. One way of writing constructors is as below. `init` here replaces the constructor in Java
```
open class Person (name:String, age: Int){
    
    val name: String
    val age: Int
    
    init{
        this.name = name
        this.age = age
    }
}
```
2. Since Kotlin simplifies the code more, the another simpler way is by assigning the value directly to the property
```
open class Person (name:String, age: Int){

    val name: String = name
    val age: Int = age

}
```
3. Kotlin goes further than this with one line of code, we can do a direct assignment and can define our properties in the constructor itself
`open class Person (val name:String, val age: Int)`

#### Modifications to getter and setter methods.
- If we want to modify how a value is returned from a class, we modify the getter in Kotlin in the following way
```
open class Person (name: String, val age: Int){
    var name: String = name
    get() ="Name: $field"

    set(value) {
        if(value!= field){
            field = value
        }
    }
}
```
`field` is a reserved word here to represent the name variable here
- There is often 1 constructor in Kotlin class, we can give default values to a constructor and then change values in any form in other/same file as shown below
```
open class Person (name:String = "Peter", val age: Int = 10){
    var name: String = name
    get() ="Name: $field"

    set(value) {
        if(value!= field){
            field = value
        }
    }
}

fun test(){
    val p2 = Person("Tom") // will create person with name Tom and age 10 (default value)
    val p3 = Person(age = 20)
    val p4 = Person(age=30, name="Thomas") //makes use of constructor overloading here, this works in Kotlin
}
```
### Data Classes
- Typical POJO classes we create in Java. These classes have fields, getters and setters to store the state of data.
- We have to create toString(), hashcode() and equals() functions if we write POJO in Java but this is all predefined in Kotlin
- This is how we create a data class, use the word `data` in beginning and parameters/properties are defined in the constructor
```
data class MediaItem(val title: String, val thumbUrl: String)

val mediaItem = MediaItem("Title", "url")
val (title, url)= mediaItem
```
- There is a difference between how class works with and without `data` keyword. 
 - `==` operator is not overriden in the class so it compares object identifiers and return false
 - `==` operator is overriden in data class and it compares properties of the class and returns true when you compares 2 objects of same class
 - `===` operator is used in Kotlin to compare objects since they are different objects, it returns false
 - data class has another function called `copy`, which helps change the value of only a single variable. If we do it in Java, we have to specify all variables and change only the one which is needed but Kotlin has a better way to help (when there are 7-10 properties in a class.
![Data Class](https://github.com/hennasingh/MyPlayer/blob/master/images/data_classes_func.PNG)

 - The iteration in data class is also easier, we could mention the parameters directly instead of the class name as shown below
```
data class User(val name:String, val age: Int)
fun test(list: List<User>){

    for ((name, age) in list){
        print(name)
        print(age)
    }
}
```
### Optimizations over Java
- Kotlin converts getters and setters into properties, for example if in a class there are variables that have getter and setter method, Kotlin access them as properties
```
title.text = item.title //setting a property
val title = title.text  //getting a property
```
- The anonymous definition of a function we do in Java is much easier done in Kotlin like
```
//Java Code
 itemView.setOnClickListener(object: View.OnClickListener {
   override fun onClick(v: View?) {
       toast("View Clicked")
   })

//Kotlin Code
   itemView.setOnClickListener{
     toast("hello")
  }
```