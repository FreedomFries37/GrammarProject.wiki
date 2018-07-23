Functions are made in grammars either by code or through an extended format file.

***

### Creating a function

##### Extended format
    func name(<rule_reference>...,...){
        ...
    }

While parsing, functions are extended into their parameter rule references.
For example, foo(<string><double>,<string>) will extend to <string><double><string>
The body of a function determines how these parameters are used. Parameter values are stored as $_number_