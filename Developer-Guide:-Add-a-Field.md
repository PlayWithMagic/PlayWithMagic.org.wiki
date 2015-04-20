The PlayWithMagic team wants to make it easy for developers to contribute their time and energy into this project.  In the early days of the project, we didn't have time to catalog everything we wanted to.  There are a large number of great features in the Issues database that need attention.  

This tutorial is intended to help contributing developers and brave magicians scratch an itch -- specifically, to add a field into the Routines dataset.  Adding a field can be a complex process.  It requires edits to several source files.  This tutorial will show you how to do it.  

Before getting started, you should read the << XXX >> Wiki page to build up a development environment.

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

  3. Start with a clean slate

    `activator clean`

  4. Test the state of the software

    `activator test`

  5. Check the code style

<< Picture >>

### The Design
For this tutorial, we'll be implementing issue #82 "Routine Viewing Angles".  << Add link >>  

It's best practice to document as much of the design intent in GitHub's Issue Tracker.

At a high level, we are going to get into three areas:
  * Add a field to the model (that's used to store the data)
  * Add a field to the view (that's used to show the data to users on web pages)
  * Add a field to tests

### The Model
Open models/Routine.java and add three private Strings:
`private String inspiration;        /* What was the inspiration for this routine. */
private String placement;          /* What routines would you put next to this. */
private String choices;            /* Why did you make some of the choices you made in the design of this routine. */`

Next, add Getters and Setters for each new field.  Here's a sample:
```
  /**
   * Get the inspiration field for the routine.
   * 
   * @return The inspiration field for the routine.
   */
  public String getInspiration() {
    return inspiration;
  }

  /**
   * Set the inspiration field for the routine.
   * 
   * @param inspiration the inspiration field for the routine.
   */
  public void setInspiration(String inspiration) {
    this.inspiration = inspiration;
  }
```

When you're done, run Checkstyle on the file to make sure everything's up-to-date.


