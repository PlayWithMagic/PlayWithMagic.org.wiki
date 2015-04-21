The PlayWithMagic team wants to make it easy for developers to contribute their time and energy into this project.  In the early days of the project, we didn't have time to catalog everything we wanted to... and we're certain we didn't think of everything.  Also, there are a number of great features in the Issues database that need attention.  

This tutorial is intended to help contributing developers and brave magicians scratch an itch -- specifically, to add a field into the Routines dataset.  Adding a field can be a complex process.  It requires edits to several source files.  This tutorial shows you how to do it.  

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
```
     git branch routineViewingAngles
     git checkout routineViewingAngles
```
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


### The HTML Form Backing Class
One would think that HTML forms are easy...  They are, generally easy to _use_, but they are quite tricky to program.  The important thing to remember with HTML forms is that all of the data that flows in/out of the fields are all strings.  Dates, integers, multi-line text fields, etc., are all strings.  An HTML form backing class helps translate data stored in the model to/from HTML strings/forms.

Open views/formdata/RoutineFormData.java

One neat thing about Play, Scala and HTML forms is that you can do some rudimentary front-end validation in this class.  For example, note the use of the @Required and @MaxLength modifiers.  These will automatically validate the HTML form data for you.  It's much better to do it here than for the database to reject the record later -- that would generate a cryptic error message for the user.  

The other thing about HTML form backing classes is that the fields are public.  Normally, this is indicative of sloppy programming (it would be if this were a model class, for example).  However, Play requires direct access to the fields.  Because this is simply a backing class, it's OK.

Here's an example of one backing class field:
```
  /**
   * What was the inspiration for this routine.
   */
  @MaxLength(value = GlobalDbInfo.MAX_LONG_TEXT_LENGTH,
      message = "This must be really inspiring.  Unfortunately, this field can't be more than " + GlobalDbInfo.MAX_LONG_TEXT_LENGTH + " characters.")
  public String inspiration;        /* What was the inspiration for this routine. */
  
```

There is another method (it's actually one of the constructors) `RoutineFormData(Routine routine)` that needs some work.  This constructor populates data from a Routine model object into the backing class.  You need to add the new fields in here.
```
  public RoutineFormData(Routine routine) {
    id = routine.getId();
    name = routine.getName();
  ...stuff deleted...
    inspiration = routine.getInspiration();
    placement = routine.getPlacement();
    choices = routine.getChoices();
  }
```

### The database
Now that we've populated the backing class from a Routine object, it's time to do the reverse... populate a Routine object _from_ the backing class.

Open models/routineDB.java... in a method called addRoutines... you'll add a few lines:
```
  public static long addRoutines(RoutineFormData routineForm) {
  ...stuff deleted...
    routine.setInspiration(routineForm.inspiration);
    routine.setPlacement(routineForm.placement);
    routine.setChoices(routineForm.choices);
```

Later in the class, you'll find another method called initTemplate() where you should add the fields.
```
    routine.setInspiration("");
    routine.setPlacement("");
    routine.setChoices("");
```

### Checkpoint
Now is a good time to:
  * Save your work
  * Run Checkstyle
  * Run your unit tests `activator test`
  * Commit your work to GitHub

### Finally:  Web Pages
Every field will be different, but in this case there are two web pages that should contain these fields:
  * EditRoutine.scala.html
  * ViewRoutine.scala.html

We will start with the EditRoutine.scala.html and add the following fields:
```
          <div class="panel panel-default">
            <div class="panel-heading">
              <h3 class="panel-title">Design</h3>
            </div>
            <div class="panel-body">
              @textarea(routineForm("inspiration"),
                rows = "3",
                label = "Inspiration",
                placeholder = "What is the inspiration for this routine?",
                help = "")

              @textarea(routineForm("placement"),
                rows = "3",
                label = "Placement",
                placeholder = "What routines would you put before or after this?",
                help = "")

              @textarea(routineForm("choices"),
                rows = "3",
                label = "Choices",
                placeholder = "Why did you make some of the choices you made in the design of this routine?",
                help = "")
            </div>
          </div>
```
After adding the fields, fire up the application with `activator run`, browse to http:\\localhost:9000 and perform the operation through the front-end.  Do some testing to make sure the data you input gets saved into the model and is available to edit.  Also make sure the edits work right.

Add the fields to ViewRoutine.scala.html
```
        <h3>Inspiration</h3>
        <p>@routine.getInspiration</p>

        <h3>Placement</h3>
        <p>@routine.getPlacement</p>

        <h3>Choices</h3>
        <p>@routine.getChoices</p>
```
...and then test this.

### Update the Unit Tests
It's great that you've added the new fields.  Although it's fully functional, you're not done yet.  You need to update a unit test to make sure future developers don't break your new code.

Unit tests have something similar to a backing class.  The tests have 'scaffolding' that puts data into HTML fields.

In test/tests/pages/EditRoutinePage.java, edit a method called `submitForm`:
```
    fill("#inspiration").with(routine.getInspiration());
    fill("#placement").with(routine.getPlacement());
    fill("#choices").with(routine.getChoices());
```
...and another method called `testContents`:
```
    assertThat(browser.pageSource()).contains(routine.getInspiration());
    assertThat(browser.pageSource()).contains(routine.getPlacement());
    assertThat(browser.pageSource()).contains(routine.getChoices());
```

With the scaffolding in place, it's time to perform the tests.
In test/tests/BasicRoutineTests.java, find the constructor called BasicRoutineTests
```
    routine1.setInspiration("Test Inspiration");
    routine1.setPlacement("Test Placement");
    routine1.setChoices("Test Choices");
```
and
```
    routine2.setInspiration("Test Inspiration 02");
    routine2.setPlacement("Test Placement 02");
    routine2.setChoices("Test Choices 02");
```

... and re-test the application
```
activator test
```

### Wrapping up
After you've made your changes and everything is working great it's time to close out the issue.  Every new feature is different, but some things to consider are:
  * There's a perpetual label in the Issues database.  Use these as a development/deployment checklist.
  * Update any documentation on the website that may have been affected by this new feature.
  * Before committing the change, review the differences and look for:
    - Any test/debugging code you accidentally left in
    - Verify the changes are your intended changes
  * When you commit the change, try to add the issue number.  For example:
<< Picture >>

### Deployment
Deploying the new change to Heroku is outside the scope of this tutorial.

Thank you for reading this tutorial.  We hope you found it helpful.  We're looking forward to seeing what gets added in the future.

### Summary
File                                  |Change
======================================|============================
app/models/Routine.java               | Add new private fields to the model.  Add getters and setters. 
app/views/RoutineFormData.java        | Add new public fields to the HTML form backing class.  Set backing class.
app/models/RoutineDB.java             | Populate Routine from backing class.
app/views/EditRoutine.scala.java      | Add new fields to the Edit page.
app/views/ViewRoutine.scala.java      | Add new fields to the View page.
test/tests/pages/EditRoutinePage.java | Add new fields to the test scaffolding.
test/tests/BasicRoutineTests.java     | 

