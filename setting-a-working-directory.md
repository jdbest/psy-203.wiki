In the first lab, we set the working directory to a specific folder where every lab for this class will live. These instructions help you do that again. If you're using [[RStudio Cloud]] and the code `getwd()` doesn't get you yours, follow the instructions on that page instead---or, if you took my suggestion, just run this:

```
setwd("/home/rstudio-user")
```

## What is a working directory? 

The working directory is the folder on your computer where you'll be storing your files, and where R assumes you're working. (For example, you might use the "Downloads" folder on most computers is located in your user folder/Downloads, e.g., mine might be in /Users/jdbest/Downloads on a Mac or in C:/Users/jdbest/Downloads on a PC.) 

Think of setting the working directory as being the step where you tell R: "this is the place where all my files for this class R." That way, it doesn't look in your Photos folder, or the folder for your Music class... and when you run commands to download and open a file, it all works. This is the sort of folder that when you go to Finder (*Mac*) or Windows Explorer (*PC*), you can find all of the files associated with this class in one place. (If you're on a shared computer, you may have limited choices. Documents folders are fine!)

([Read more about working directories in R and RStudio](https://support.rstudio.com/hc/en-us/articles/200711843-Working-Directories-and-Workspaces).)

## How do I check the current working directory?

Use this code (alone, with nothing in the parentheses):

```
getwd()
```

If the directory it prints is the folder you want, then you're set!

## How do I set my working directory?

First, open RStudio or RStudio Cloud. Then:

### Through the top menus

1. Go to the **Session** menu, and select **Set Working Directory**. 

2. Navigate to whatever folder you'll be using for this class. (You might want to use something like /yourusername/Bard/PSY 203/labs -- but anything is fine so long as you know where it is.) 

You might want to save the code that prints to the Console for use later---or permanently set your working directory (see below). 

### Through the File pane

1. In the File pane (section) on the bottom right of RStudio, navigate to the folder you've created for this class. 

2. Click the More button at the top of the pane, then click "Set as Working Directory." 

You might want to save the code that prints to the Console for use later---or permanently set your working directory (see below). 

### Through code

1. In the Console, use the `setwd()` command, with the directory in quotation marks. For example, if your intention is to use a folder like something like /yourusername/Bard/PSY 203/labs, you might run the following code: 

```
setwd("~/Bard/PSY 203/labs")
```

The "~" tells R that it's your user directory. 

If you get an error like `Error in setwd("~/this/jdbest") : cannot change working directory`, that likely means that the directory you're trying to set doesn't exist (check that you've spelled everything right!). If you get an error like `Error: unexpected '/' in "setwd(~/"`, you forgot the quotation marks (add them around the path to the directory). 

## Permanently set your working directory. 

You can permanently set your working directory using the Tools Menu. 

1. Go to **Tools** menu, and select **Global Options**.
2. Under "Default working directory", click the "Browse..." button. 
3. Navigate to the folder you want to use. 