RStudio Cloud allows you to run R through RStudio in a web browser. It's a great option if you don't have a computer on which you can download and run R. It also syncs between browsers because you're logging in to an account. 

If you're running into installation errors, [[Installation Errors and Problems#In RStudio.Cloud|click here]]. 

## File system

Files are stored on the cloud, too. When you first log in to a workspace, you'll see the Files tab in the bottom right of the screen. You'll see a small image of a blue cloud, and the words "Cloud > project". Once you change your working directory to "/home/rstudio-user", the Files tab won't also update. 

**To switch your Files pane to show the working directory, do the following:**

At the top right of the pane, you'll see an R in a cube and a "...". Click the ...; a pop up will appear, which says "Path to folder (use ~ for home directory)". Type a ~ and hit enter. 

**To permanently change you working directory:**

In the top-level menu, click the *Tools* > *Global Options*. A dialog will appear. Under General Settings (the first thing that shows up), you'll see "Default Directory (when not in a project):" Click *Browse...*, and then the ... at the top right of the dialog. Again, type a ~ and click okay. Click Choose. Click OK.