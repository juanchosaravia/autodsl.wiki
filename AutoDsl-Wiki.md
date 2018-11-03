# Introduction
AutoDsl is an annotation processing library to generate DSL (Domain Specific Language) from your Kotlin classes.

DSL is a great way to provide abstraction from a particular application domain so your users/clients can easily interact with your systems/libraries/apis in a more readable way.

# Annotations
The library comes with a set of annotations that will tell the processor how to generate your DSL. The annotations covers most of the common cases and for more advance one we will see later how to achieve them.

## @AutoDsl
The main annotation is `@AutoDsl` which instructs the processor to produce your DSL. 

Let's review a simple scenario that will guide us to understand more complex scenarios:
```
@AutoDsl
class Person(val name: String)
```

This is going to produce a DSL for `Person`, so now you can create this instance like this:
```
val me = person {
    // init block
    name = "Carlos Gardel"
}
```

Behind the scene the `AutoDsl` is producing a `Function` and a `Builder`.
The Builder `PersonAutoDslBuilder` is the mutable object where you will be able to initialize all your variables, so `Person` can remains as a non-mutable object and the function `person` to create the `Person` instance using the builder.

```
fun person(block: PersonAutoDslBuilder.() -> Unit): Person = PersonAutoDslBuilder().apply(block).build()

@AutoDslMarker
class PersonAutoDslBuilder() {
    var name: String by Delegates.notNull()
    fun withName(name: String): PersonAutoDslBuilder = this.apply { this.name = name }
    fun build(): Person = Person(name)
}
```

#### Required vs Optional parameters
By default all properties are treated as Required so in this case if you don't provide a `name` for person then at runtime you will receive an exception indicating that this field `name` is required and must be set. 
In order to indicate is Optional you just need to set the property as nullable type with the `?`. 
So if I update Person class like this it will not throw an exception and the variable will be initialized with a `null` value:

`class Person(val name: String?)`
