How to replace String.format in Kotlin
```
 val textView = findViewById<TextView>(R.id.textView)
     textView.text = "Hello Kotlin"
 myToast("Hello ${textView.text}, how are you ?")
```
where myToast is a function that displays a Toast.

### Exercise - Add a click listener to a button, which shows a Toast with the content of the EditText.
There are two ways to do above
1. Calling `onClick` in the xml with `android:onClick="onClick"`
```
fun onClick(buttonView : View){
        val editText = findViewById<EditText>(R.id.editTextMessage)
        myToast("Hello User, You typed \"${editText.text}\" in the EditText")
    }
```
2. setting onClick Listener
```
val editText = findViewById<EditText>(R.id.editTextMessage)
val button = findViewById<Button>(R.id.button)
   
    button.setOnClickListener {
       myToast("Hello User, You typed ${editText.text}")
        }
```

