This is a list of errors that you are likely to see as you try to run R code. This is *not* where you will find information on [[installation errors|Installation errors and problems]] that you might run into as you try to get R, RStudio, and the first lab running.

## Most common mistakes that you should be on the lookout for:

* Sometimes you're not sure about whether something should be in quotation marks:
    * Are you missing quotation marks? (e.g., are you trying to refer to a character string---a word or letters that isn't a variable?) **Fix**: try adding them. 
    * Should you **not** have quotation marks? Are you trying to refer to a variable? Most of the time, you want to refer to a variable without quotation marks in the parentheses of a function. **Fix**: remove the quotation marks. 
    * Generally speaking, functions (like `c()` or `ggplot()` or `select()`) should not have quotation marks, and neither should variables, but basic text (character strings) should. 
* Did you copy the code from chat or an email? Sometimes that leads to errors because of formatting:
    It's possible that you've got "curly quotes," meant to look pretty---but not what R is expecting! These are examples of curly quotes: &ldquo; and &rdquo;, \`, &lsquo; and &rsquo;. Fix: retype the quotation marks so they look like ' for single quotes or " for double quotes. 
    * It's possible that you accidentally copied a line break that threw an error. **How you'll know**: "Error: unexpected input in " (your code). If you press up in the console to view your history, you'll see a red-highlighted middot (&middot;). **Fix**: delete the red-highlighted middot and re-run your code.
* RStudio tries to automatically close quotes and parentheses, but we can still mess this up:
    * Are there open parentheses ( that are not closed )? **Fix**: close the parentheses.
    * Are there open quotation marks that are not closed? **Fix**: close any quotation marks. 
* Is there a comma between each of the arguments (e.g., `data.frame(x = 1, y = 2)`) but no *extra* commas (e.g., `data.frame(x = 1, y = 2, )`, where the final comma will result in the error "argument is missing, with no default") **Fix**: insert commas between all arguments. Remove extraneous commas. 
* Are the functions spelled correctly? Are the variable names spelled correctly? **Fix**: Spell everything correctly. 
* Are you capitalizing where you should not be? (Or vice versa.) **Fix**: Use lower-case variable names wherever possible. 
* Are you in the right working directory? **Fix**: Try running `getwd()` to check. [[Change your working directory if needed|setting a working directory]]. 
* Does the variable you're referring to *exist*? Have you created it yet and saved it to the environment? (Or is it something you used before, but not currently.) **Fix**: look in the Environment pane and see if the variable exists. Alternatively, run the name alone in the Console: does something print out? If not, you have not yet defined the variable. 
* If you're making a comparison (e.g., greater than, less than, equivalent to): are you using the right relational operator? Remember that you say "equivalent to" with two equal signs `==`, not just one. **Fix**: Use the correct comparison operator. 
* Is code currently running? If you're using a tutorial or have code running, you will see a red stop sign in the top-right of the Console. That means code is running! **Fix**: Close the tutorial if you want to run other code. Alternatively, hit the stop sign. 
* If using the chain (`%>%`) from `dplyr` and the `magrittr` package, have you written it correctly? It's a greater than sign `>` sandwiched by two percentages `%`, not a bar `|`, slash, `/`, or anything else. **Fix**: use the chain as `%>%` unless you mean something else!
* Did you try using the chain `%>%` with a `ggplot()` call? `ggplot2` ADDS layers on using the plus sign `+`. **Fix**: Use a plus sign `+` to add layers and geoms to the initial `ggplot()` call.

## Some specific errors, and what they might mean

In the below examples, "name" is a stand-in for what you might see.

```r
> Error: object 'name' not found
```

You asked R to do something with a variable that doesn't exist. 

```r
argument is missing, with no default
```

You *either* tried running a function that needs more information (e.g., running `mean()` without anything in the parentheses), **or** you tried running a function with a trailing comma (e.g., running `data.frame(x = 1, y = 2, )`). 

```r
argument 3 is empty
```

You have an extra comma in your code, e.g., `c(1,2,)`

```r
Parsed with column specification:
... 
```

This is not an error; this is just `read_csv()` from the package `readr` telling you how it read the data.

```r
Error in FUNCTION : could not find function "FUNCTION"
```

You have either misspelled the function name or, if it is spelled correctly, you have not yet loaded the package that it comes from. Try running `library(PACKAGENAME)` with the all-caps text replaced with the name of the package, e.g., `ggplot2` or `dplyr`.



## Links

Many other folks have compiled lists of common errors in R, and this list is indebted to them. Here are two; I will add others as I find them:

* Wendy Huynh's *R for Graduate Students* has a page on [troubleshooting](https://bookdown.org/yih_huynh/Guide-to-R-Book/trouble.html)
* The `argh` [package](https://github.com/ColinFay/argh) tries to explicate common errors in R
