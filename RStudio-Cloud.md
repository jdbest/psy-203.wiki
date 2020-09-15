RStudio Cloud allows you to run R through RStudio in a web browser. It's a great option if you don't have a computer on which you can download and run R. It also syncs between browsers because you're logging in to an account. 

If you're running into installation errors, [[click here|Installation Errors and Problems#in-rstudiocloud]]. 

## Files on RStudio Cloud

Files are stored on the cloud, too. When you first log in to a workspace, you'll see the Files tab in the bottom right of the screen. You'll see a small image of a blue cloud, and the words "Cloud > project". Once you change your working directory to "/home/rstudio-user", the Files tab won't also update. You can change it with the following code:

```
setwd("/home/rstudio-user")
```

### To switch your Files pane to show the working directory, do the following

At the top right of the pane, you'll see an R in a cube and a "...". Click the ...; a pop up will appear, which says "Path to folder (use ~ for home directory)". Type a ~ and hit enter. 

### To permanently change your working directory

In the top-level menu, click the *Tools* > *Global Options*. A dialog will appear. Under General Settings (the first thing that shows up), you'll see "Default Directory (when not in a project):" Click *Browse...*, and then the ... at the top right of the dialog. Again, type a ~ and click okay. Click Choose. Click OK.

### To save a file from RStudio.Cloud to your computer (cf. [[Exporting in Rstudio.Cloud]])

1. In the Files pane, click the checkbox to the left of the relevant file or folder. 
2. In the same pane, look up to the menu that has a blue gear and says _More ▼_. Click that, and then click _Export_.
3. Click Download.

You'll then need to find the file on your own computer---probably in your downloads folder.

*Note that if you are working on files within RStudio Cloud, you must save them first and then export them to your own computer.*

Read more info on this from RStudio directly: <https://support.rstudio.com/hc/en-us/articles/200713893-Uploading-and-Downloading-Files>