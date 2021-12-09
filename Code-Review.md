## Code review checklist

Preparing a code for review is an important step and a checklist allows the developer to take a step back and look at his/her code more objectively before handing the code on to the reviewer.

-  **Class Naming Convention**

   -  [ ] BEM - Block, Element, Modifier methodology

-  **HTML**

   -  [ ] remove inline styles
   -  [ ] add an alt attribute to all images
   -  [ ] have clear comments

-  **Functions**

   -  [ ] The function's name is clear and helpful
   -  [ ] The parameter names are clear and helpful
   -  [ ] Default parameters are used if possible
   -  [ ] Prefer arrow functions over the function keyword

      -  **The function body should _Not_ ...**

      -  [ ] Have extra comments that are not about the solution's strategy
      -  [ ] Have any user interactions (`prompt`, `alert`, `confirm`)
      -  [ ] Have any `console` calls (`.log`, `.assert`, ...)
      -  [ ] Have any `debugger` statements

-  **Variables**

   -  [ ] Variables have names that help understand the strategy
   -  [ ] Use let or const to declare a variable
   -  [ ] Declare variables in the smallest scope possible

-  **Readability**

   -  [ ] The code is written as simply and clearly as possible
   -  [ ] Use short, clear comments to describe the strategy

-  **Formatting**

   -  [ ] The code was formatted just before pushing
   -  [ ] No errors occurred while formatting the code

-  **Linting**
   -  [ ] There should be no linting errors or warnings
   -  [ ] Spelling should be correct in all code
   -  [ ] The code was linted just before pushing
