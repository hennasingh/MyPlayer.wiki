- Extension functions are one of the great wonders of Kotlin. It helps to add extra functions to classes that you do not have access to the code.The advantage of using extension functions in Kotlin is that we don't need to pass the object as an argument. The extension function acts as part of the class, and we can implement it using `this` and all its public methods.  for example toast function that can be used by any *Context* objects and whose type extends *Context*, such as *Activity* or *Service*
```
fun Context.toast(message: String){
    Toast.makeText(this, message, Toast.LENGTH_SHORT).show()
```
- Application context can also call this function
`applicationContext.toast("Message")`
- You can declare extension functions anywhere, so a common practice is to create files that hold a set of related functions.
- Some examples of Extension function calls are as below
```
fun RecyclerView.ViewHolder.toast(message:String)= itemView.context.toast(message)

fun ViewGroup.inflate(layoutRes: Int) = LayoutInflater.from(context).inflate(layoutRes,this,false)

fun ImageView.loadUrl(url: String) = Picasso.get().load(url).into(this)
```
### Reified and Inline Functions
*need to explore more on this*


