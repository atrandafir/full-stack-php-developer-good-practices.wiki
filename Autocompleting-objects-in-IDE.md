Basically when you do the coding you can have every variable and object and property available to autocomplete and to click and go to definition, or you don't.

But I consider this is a very good practice.

To be able to write: $class->property and have all the properties autocompleted.

To be able to click on $object and go to it's definition and so on.

Depending how you're writing code and what IDE you're using, this can come out of the box, or not.

But you should make sure you implement this as a standard in your application:

Ways you can do it:

- Specifically set variable Tye inside function argumentns, example: fucntion sayHello(Person $person, string $message)
- Add /* @var Person $person */ inside view files or functions to have the same effect