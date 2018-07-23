Rule references in extended mode can use certain tags for a variety of uses

### local(`<string>`) 
Saves all terminals caught in the rule reference as a variable that can be called in only that recursion level using $(local:<string>)
  
### global(`<string>`) 
Saves all terminals caught in the rule reference as a variable that can be called at any point after it has been declared as $(global:<string>)
  
### gAdd(`<string>`) 
Adds all terminals caught in the rule reference to a predefined group
  
### existsIn(`<string>`)
Modifies the output of boolean output of the parse, where even if it is successfully parsed, if the caught terminals do not already exist in the group specified, the parse counts as failed