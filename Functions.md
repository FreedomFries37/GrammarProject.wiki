Functions are made in grammars either by code or through an extended format file.

***

### Creating a function

##### Extended format
    func name(<rule_reference>...,...){
        ...
    }

While parsing, functions are extended into their parameter rule references.
For example, foo(<string><double>,<string>) will extend to <string><double><string>
The body of a function determines how these parameters are used. Parameter values are stored as $_number_ based on what number parameter they are. The terminals of the input are what replace the variables when using a function reference.
##### Example
    func surround_number(<char>){  
        <number>$0  
    }
<surround_number()>
extends to <char:local(0)> only initially. Once <char> is parsed, the function re-extends to <string>$(local:0)

STRING: '89' STACK: <surround_number()>  
STRING: '89' STACK: <char>  
STRING: 89'  STACK:   
STRING: 89'  STACK: <number>$(local:0)  
STRING: '    STACK: $(local:0)  
STRING: '    STACK: '  
STRING:      STACK:  

_Sidenote_: the given function could also be written as `<char:local(x)><number>$(local:x)`