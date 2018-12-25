Enums are very simple because they are practically the same as those in Java
`enum class Type {PHOTO, VIDEO }`

## Flow Control and When Expression
Different ways to use When expression in Kotlin
```
fun test(type: MediaItem.Type) {
    when(type) {
        MediaItem.Type.PHOTO -> print("photo")
        MediaItem.Type.VIDEO -> print("video")
    }

}
fun test1(view: View){
    when(view){
        is TextView -> view.text = "Hello"
        is ViewGroup -> view.childCount
    }
}
fun test3(view: View){
    val stringType = when(view){
        is TextView -> "textView"
        is ViewGroup -> "viewGroup"
        else -> "unknown"
    }
    val myInt = if(view is TextView) 20 else 0
}
```

### Kotlin Android Extensions
These expressions allow accessing views directly without the need of `findViewById` calls
```
 fun bind(item: MediaItem){
            itemView.media_title.text = item.title
            itemView.media_thumb.loadUrl(item.thumbUrl)
            itemView.media_video_indicator.visibility = when (item.type){
             MediaItem.Type.PHOTO -> View.GONE
             MediaItem.Type.VIDEO -> View.VISIBLE
         }
```
This happens because of the synthetic import that Android does behind the scenes
`import kotlinx.android.synthetic.main.view_media_item.view.*`

### Ninja Functions
There are some functions in Kotlin library that help simplify our code
**with**
```
with(itemView){
 media_title.text = item.title
 media_thumb.loadUrl(item.thumburl)
}
```
**apply**
```
val textView = TextView(this).apply {
 text ="apply rules"
 textSize =20f
 setOnClickListener {
 toast("Yeah!")
}
```
**let** - used when we are dealing with nulls
```
textView?.text?.let{
toast(it.toString())
}
```


