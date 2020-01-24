# Source Files
* A file should be fewer than 2,000 lines of code

* The source file is organized with `documentation` comment, `package` declaration, followed by a `class` comment, imports grouped (static last), class/interface signature

# Naming
* **File Names** should be `CamelCase` ending with `.Java` matching the class name

* **Methods** should be `verbs` in mixed case, capitalizing each internal word i.e., `run();` or `runFast();`

* **Constants** should be `uppercase` with an underscore between each word i.e., `int MIN_WIDTH = 44;`

* **Variables** `describe` what the variable contains, attempt to keep the name `short` and avoid using metadata within the name

# Prefer and Avoid
* **Indentation:** stick to tabs and stay consistent, spacing is important to make your code legible
* **Line Length:** Up to 70 to 120 characters, depending on the affect on its readability. Avoid horizontal scrolling within your code. Also place line breaks after commas or operators
* **Ternary Operators** are essentially shortened forms of if else statements that take three operands. Here is a recommended practice: 
`alpha = (aLongBooleanExpression) ? beta : gamma`
* **Switches** are another shortened version of if else statements. Always have a default case even w/out code. Here is a recommended practice: 
```
switch(myAnswer) {
  case 1:
    statements;
    break;
  case 2:
    statements;
    break;
  default:
    statements;
}
```
* **Exception Messages:** avoid overly long and poorly indented messages. Here is a recommended practice:
```
throw new IllegalStateException("Failed to process"
    + " request " + request.getId()
    + " for user " + user.getId()
    + " query: '" + query.getText() + "'");
```
* **Iterators and Streams:** remember to ident consistently to make the debugging process easier. The difference between the two is that Iterators are used to traverse and allow modification to arrays or strings, while Streams are non-interfering

* **Declarations and Assignments:** One declaration or assignment per line is recommended. *Avoid* local declarations that have the same name of higher-level declarations, also declarations should always be at the beginning of blocks i.e.: 
```
public void doSomething() {
  int apple; // beginning of doSomething block
  if (condition) {
    int banana; // beginning of if block
    int apple; // AVOID THIS
    statements;
  }
}
```

* **Spacing and Line Breaks:** 
  * dadfs

* *Magic Rule:* When in doubt always look it up, if still stumped then ask a fellow teammate