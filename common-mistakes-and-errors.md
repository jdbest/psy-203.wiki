This is a list of errors that you are likely to see as you try to run R code. This is *not* where you will find information on [[installation errors|Installation errors and problems]] that you might run into as you try to get R, RStudio, and the first lab running.

You're welcome to read through this; it should also be searchable in the box at the right of this text.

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
* Are you using a `dplyr` function with the chain (`%>%`) operator, and you're not getting the intended result? Once you name the data frame at the start of the line, you don't name it again. e.g., this is wrong: `dataframe %>% filter(dataframe$variable == "this")` while this is correct: `dataframe %>% filter(variable == "this")`. **Fix**: only name the data frame at the beginning of a set of chains when using `dplyr` functions like `filter()`, `select()`, `mutate()`, or `summarize()`. 
* Are you misreading [scientific notation](https://www.mathsisfun.com/numbers/scientific-notation.html)? If you're seeing numbers like `1e+42` or `1e-23` these are in scientific notation---the "e" is equivalent to writing 1 &times; 10^42 or 1 &times; 10^-23. Also, do remember that the latter is *very small*. 
* Did your entire R Markdown document go gray? You've deleted the ``` or put code on the same line as either the ``` or the ```{r} code; nothing else should be on those lines. **Fix**: Scroll up in the R Markdown document till you find the line with the problem, and delete everything after the third tick mark \` or the closing curly bracket }. In the future, be careful to only write code **inside** of the code chunk, and not above or below it. 
* Do you see a "clock" icon when you try to run code? You likely have code currently running. It might be a tutorial from `learnr`, in which case you should close it or open up a new session of RStudio. **Fix**: Let the code finish running if you know what it was, close the tutorial, or press the "stop sign" icon to interrupt. 
* A bunch of code printed to the console rather than anything happening. **Fix**: make sure that there are parentheses. Without the parentheses, R interprets this as you wanting the code behind the function. 


## Some specific errors, and what they might mean

In the below examples, words in all-caps refer to something you might see, e.g, the name of a variable or function.

```
> Error: object 'VARIABLE' not found
```

You asked R to do something with a variable that doesn't exist. If you're pretty sure it *does* exist, is it possible that it's a column inside of a data frame? In that case, be sure to name the data frame before using the column, with `DATAFRAME$COLUMN` or with `dplyr` methods like `DATAFRAME %>% select(COLUMN)` -- in the latter case, are you missing a chain (`%>%`)? 

```
argument is missing, with no default
```

You *either* tried running a function that needs more information (e.g., running `mean()` without anything in the parentheses), **or** you tried running a function with a trailing comma (e.g., running `data.frame(x = 1, y = 2, )`). 

```
argument 3 is empty
```

You have an extra comma in your code, e.g., `c(1,2,)`

```
Parsed with column specification:
... 
```

This is not an error; this is just `read_csv()` from the package `readr` telling you how it read the data.

```
Error in FUNCTION : could not find function "FUNCTION"
```

You have either misspelled the function name or, if it is spelled correctly, you have not yet loaded the package that it comes from. Try running `library(PACKAGENAME)` with the all-caps text replaced with the name of the package, e.g., `ggplot2` or `dplyr`.

```
$ operator is invalid for atomic vectors
```

You're using the `$` to try to select data from a vector---not a data frame; there aren't named variables here. You need to use the classic subsetting we learned in [Lab 1](../blob/master/01-lab-instructions.md). Example: if `x <- c("a", "b", "c")`, you can call `x[2]` to get the answer "b", but you cannot call `x$b` without getting this error. 

```
invalid (do_set) left-hand side to assignment
```

You've used `->` instead of the assignment operator, `<-`

```
Error in table(VARIABLE) : attempt to make a table with >= 2^31 elements
```

You might be trying to create a `table()` of some column in your data frame, but you've probably called the function on the full data frame instead

```
attempt to use zero-length variable name
```

Did you include the ``` from the R Markdown document when you ran your code?

```
cannot open file .* : No such file or directory
```

Are you in the correct working directory? Check with `getwd()` and [[change it if needed|setting a working directory]].

```
Error: Problem with `filter()` input `..1`.
x Input `..1` must be a logical vector, not a double.
```

You need to use a **logical** statement inside `filter()`. Review in [Lab 2](../blob/master/01-lab-instructions.md).

```
non-numeric argument to a binary operator
```

You're trying to do something mathematical (like adding!) with something that isn't a number. For example, you might get this error if you ran `5 - "five"`. R doesn't know this is 0! 

## Some troubleshooting suggestions

1. Before assigning a value to a variable with `<-`, check to see that the code works. e.g., before writing
```r
newdataframe <- data.frame(x = c(1,2,3),
                           y = c(4,5))
```

You could simply run

```r
data.frame(x = c(1,2,3),
           y = c(4,5))
```

... which would highlight the error!---"arguments imply differing number of rows"---you have three items in x, but only two in y. 

2. If you **do** run into an error, run your code a bit at a time. For example, in a series of chained statements using the `%>%` chain, you might run the first one, then add in the second bit, and then the third. At each step, does it look like you think it should? Alternatively, comment out code that isn't working to make sure everything *else* works. 

3. **Rubber duck debugging**: Explain what's wrong to an inanimate object. If that feels too weird, write me an email explaining, in detail, what's wrong. The process of explaining the error frequently helps to resolve the error. 

4. Take a break and come back to it. (Or: go back a step and then come back to it.) 

5. Open up the data---click on the variable name in the Environment pane and take a look, or use the `str(DATANAME)` command. Is the variable the one you think you're using? 

6. Start with code that already works. I frequently give you code in the tutorials and exercises, and you've written your own code... did it work? Well, go back to that, and try to adapt it to your current problem. It's better to start with an existing structure that you know works as you'd expect. 

## Common errors in knitting a document

* Make sure to load your packages at the top.
* When you wrote your code, it might not have been in order. But knitting a document *only* runs your code, in order. 
* Errors in your code? It won't knit. Some errors (e.g., writing `5 + 5` instead of `5 + 6`) obviously are "wrong" but R won't have problems. But many of the above errors will give you an issue. That's okay! If they do, you can fix the errors and knit again. If you can't fix the errors, then you can try commenting out your code -- use a # before each line, like so: 

```r
# this code doesn't work:
# data.frame(c(4,5,,3))
```

By definition, R won't try to run comments as code, so the document will work fine. 

* If you're loading a package, make sure you load it before using any of the functions from it!

I'll add more here as they come up.

## Errors not covered here.

Looking through this didn't help? Try one of the following:

* Look up the help for the relevant function. You can always look---even if the help is somewhat confusing. Search `help(FUNCTION)` with your FUNCTION of interest. 
* Google it. Copy the error into your favorite search engine and see whether that helps. (Drop your variable names from the search for more general searches.)
* Look on Stack Overflow. We'll go over posting there, later in the semester.

## Links

Many other folks have compiled lists of common errors in R, and this list is indebted to them. Here are two; I will add others as I find them:

* Wendy Huynh's *R for Graduate Students* has a page on [troubleshooting](https://bookdown.org/yih_huynh/Guide-to-R-Book/trouble.html)
* The `argh` [package](https://github.com/ColinFay/argh) tries to explicate common errors in R
