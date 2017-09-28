## Classes and interfaces
### Data Classes
Useful to create model classes. It create getter/setter, equals/hashCode, toString(), copy()

`data class Book(var author: String, var title: String)`

### Interfaces
    interface MyInterface {
        fun bar()
        fun foo() {
          // optional body
        }
    }

## Singleton
Use `object` to declare a singleton:

    object AdapterConstants {
        val NEWS = 1
        val LOADING = 2
    }

## Extend and Implement
Use ':' to extend or implement.

`class MainActivity : AppCompatActivity()`

## Functions
Use the “fun” keyword and the return type is added to the end. Don't specify return type if it returns void.

`fun main() { ... }`

or

`fun main(args: Array<String>) : String { ... }`

We can define default values in the parameters of a function:

`fun inflate(layoutId: Int, attachToRoot: Boolean = false): View {}`

## Extension Functions
Extension functions allow us to extend the functionality of a class by adding new functions.

For example, this will add `inflate` function to `ViewGroup` class:

    fun ViewGroup.inflate(layoutId: Int): View {
        return LayoutInflater.from(context).inflate(layoutId, this, false)
    }


## Android Extensions
Android library to add convenients extension method.
Add `apply plugin: 'kotlin-android-extensions'` to build.gradle

It allows us to avoid using `findViewById`

    <android.support.v7.widget.RecyclerView
        android:id="@+id/news_list"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

We are going to be able to access **news_list** directly now: **`news_list`**`.setHasFixedSize(true)`

## Values and Variable
Use `var` for variables and `val` for constants. The variable type is automatic but can be specified.
There is no primitive types, we don’t use “double” but “Double”. This is because everything in Kotlin is an object.

    val price = 100                  // Int
    price = 30                       // don't compile! it's a constant
    var total = price * 3            // Int
    val name = "Juancho"             // String
    val lastname : String = "Keddit" // explicit type definition
    var size : Double = 30.0
    var time : Float = 15f

Cast a variable with `as`:

`var test = 15 as Double`

## Nullable
Use `?` to make a variable nullable.

    val a : String = null             // Don't compile!
    val context : Context? = null     // Ok!
    val res = context?.getResources() // not crash, res will be null


## Delegated Properties
### Lazy properties
Lazy property will be executed just when you use it and just the first time.

    val lazyValue: String by lazy {
        println("computed!")
        "Hello"
    }

    fun main(args: Array<String>) {
        println(lazyValue)
        println(lazyValue)
    }

This example prints:

_computed!_

_Hello_

_Hello_

## Range
Create a range of numbers (Int, Long and Char types) by using an expression like `1`**`..`**`10`

`for (i in 1..10) {}`

## Other
* `;` are optional.
* In order to create a new object in Kotlin you don’t need to use the “new” keyword.
* Create a modifiable list `val news = mutableListOf<RedditNewsItem>()`
* Exclude items from a list with `filter` : `list.filter { condition }`. Use `it` for a reference to each element
* `Map` is used to transform a list: `list.map { it as String }`. Use `it` for a reference to each element
* Try [Anko](https://github.com/Kotlin/anko)