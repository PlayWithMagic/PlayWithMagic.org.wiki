The PlayWithMagic team wants to make it easy for developers to contribute their time and energy into this project.  In the early days of the project, we didn't have time to catalog everything we wanted to.  There are a large number of great features in the Issues database that need attention.  

This Wiki page is intended to help contributing developers and brave magicians scratch an itch -- specifically, to add a field into the Routines dataset.  Before getting started, you should read the XXX page to build up a development environment. 

### Starting Point
You need to find the 'head' of the development tree.  The head is usually going to be the right-most branch in the Graphs/Network page.  

<< Image of tree >>

You'll note from the image that the current head is Milestone-2.  The head branch will likely be constantly changing, so the most surefire way to find it, however, is to ask one of the current developers.  Why isn't the head gh-pages?  It's because gh-pages is the branch reserved for the Project Webpage.  You won't find any actual application source code in that branch.

Once you've found the current head, you should create your own private development branch.  This allows you to commit your work into GitHub periodically (for backups, as a save point, etc.) without breaking the mainline branch.  When you're done, and everything is tested, you can merge the branch into the mainline.

Let's get started:
  1. Switch to the head branch.
     `git checkout Milestone-2`

  2. Create your development branch.
     `git branch routineViewingAngles`
     `git checkout routineViewingAngles`

<< Picture >>
