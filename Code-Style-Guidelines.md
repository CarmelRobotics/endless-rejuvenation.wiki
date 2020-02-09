### Magic Rule: When in doubt, look it up. If still stumped, then ask a fellow teammate
# Source Files
* A file should be fewer than 2,000 lines of code

* The source file is organized with `documentation` comment, `package` declaration, followed by a `class` comment, imports grouped (static last), class/interface signature

# Naming
* **File Names** should be `CamelCase` and ending with `.Java` matching the class name

* **Methods** should be `verbs` in mixed case, capitalizing each internal word i.e., `run();` or `runFast();`

* **Constants** should be `UPPERCASE` with an underscore between each word i.e., `int MIN_WIDTH = 44;`

* **Variables** `describe` what the variable contains, attempt to keep the name `short` and *avoid* using metadata within the name

# Prefer and Avoid
* **Indentation:** Spacing is *very* important to make your code legible
  * Stick to tabs and stay consistent
* **Line Length:** 
  * *Avoid* horizontal scrolling within your code
  * Up to 70 to 120 characters, depending on the affect on its readability
  * Place line breaks after commas or operators

* **Ternary Operators** are essentially shortened forms of if else statements that take three operands. Here is a recommended practice: 
`alpha = (aLongBooleanExpression) ? beta : gamma`
* **Switches** are another shortened version of if else statements
  * Always have a default case even w/out code. Here is a recommended practice: 

``` https://guides.github.com/features/mastering-markdown/
switch (myAnswer) {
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
* **Exception Messages:** 
  * *Avoid* overly long and poorly indented messages. Here is a recommended practice:
```
throw new IllegalStateException("Failed to process"
    + " request " + request.getId()
    + " for user " + user.getId()
    + " query: '" + query.getText() + "'");
```

* **Declarations and Assignments:** 
  * *Avoid* local declarations that have the same name of higher-level declarations
  * One declaration or assignment per line is recommended
  * Declarations should always be at the beginning of blocks, here is an example:
```
public void doSomething() {
  int APPLE = 1; // beginning of doSomething block
  if (condition) {
    int BANANA = 2; // beginning of if block
    int APPLE = 3; // AVOID THIS
    statements;
  }
}
```

* **Spacing and Line Breaks:** 
  * *Avoid* removing lines of code or blank space at the expense of readability
  * 1 blank line between methods and 2 black lines after constructors, static blocks, and inner classes are recommended
  * Always space pad operators i.e., `int apple = a + b + 1;`
  * Open brace "{" appears at the end of the same line as the declaration or method, and the closing brace "}" is indented on its own line
* **Comments:** Comments should be used to give overviews of code and provide additional info not available within the code
   ## *Avoid* too many comments, if you feel compelled to add a comment, consider rewriting the code to make it clearer

* **Documentation:** the purpose of this is to generate API documentation in HTML format from your java code. 
  * Make sure it starts with `/**` and ends with `**/ ` Here are some key `tags` that you can use to enhance the quality of your documentation:
```
   @author             => @author Raf
   @code               => {@code A<B>C} 
   @deprecated         => @deprecated deprecation-message 
   @exception          => @exception IOException thrown when 
   @link               => {@link package.class#member label} 
   @param              => @param parameter-name description 
   @return             => What the method returns
   @see                => @see "string" OR @see <a ...></a>
   @since              => To indicate the version when a publicly accessible method is added
```
For more info on writing documentation visit this link: https://www.oracle.com/technetwork/java/javase/tech/index-137868.html

# Comparisons and Explanations
* **Iterators and Streams:** The difference between the two is that Iterators are used to traverse and allow modification to arrays or strings, while Streams are non-interfering
  * Remember to ident consistently to make the debugging process easier
* **Arrays and Array Lists**
  * Arrays have fixed size but array lists have variable sizes. Since the size of arrays are fixed, the memory gets allocated at the time of declaration. Therefore, arrays are very fast.
  * It is much easier to add or remove elements from array lists than arrays
  * Arrays can be multi-dimensional, but array lists can only be one dimension
* **Abstract Class and Object Class:** Abtract classes are used to define characteristics, whereas object classes are used to define its properties and behaviors
* **Try, Catch, Throw, and Finally:**
  * Try is a statement that define a block of code to be tested for errors while it is being executed
  * Catch is a statement that defines a block of code to be executed if an error occurs in the try block
  * Throw allows you to create a custom error that will appear in the terminal, use outside of a try and catch
    `throw new PreferredException("Preferred output");`
  * Finally is a statement that executes after try and catch, regardless of the result. When dealing with large amounts of code, attempt to implement finally as much as possible to prevent memory leaks
   ```
    try {
       // block of code
    }
    catch (Exception e) {
       // output something to alert an error occurred
    }
    finally {
      System.out.println("Try catch finished");
    }
   ```
* Difference between single quotes and double quotes: single quotes when concatenating using '+', will output the primitive conversion which is in number, while double quotes in the same situation will output the letters
* Lambdas: 
# A few more points
* Always use `@Override` annotation when overriding
* Encourage use of `@Nullable` when field or method returns null
* While instantiating a String object, constructors should be avoided and instantiation should happen directly. For example: 
```
String bad = new String("Hello World!");
String good = String("Hello World!");
```

## Keep In Mind: Every great programmer is just a great researcher
