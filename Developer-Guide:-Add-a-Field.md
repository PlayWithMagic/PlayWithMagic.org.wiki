The PlayWithMagic team wants to make it easy for developers to contribute their time and energy to the project.  When we started out, we didn't have time to catalog everything we wanted to... and we're certain we didn't think of everything. There are also a number of great features in the Issues database that need attention.  

This tutorial is intended to help contributing developers and brave magicians scratch an itch — specifically, add a field into the Routines dataset.  Adding a field requires edits to several source files.  This tutorial shows you how to do it.

Before getting started, you should read the [Developer Guide Wiki](https://github.com/PlayWithMagic/PlayWithMagic.org/wiki/Developer-Guide) to build up a development environment.

### Starting Point
You need to find the 'head' of the GitHub development tree.  The head is usually going to be the right-most branch in the Graphs/Network page.  

![Image of tree](https://github.com/PlayWithMagic/PlayWithMagic.org/raw/master/doc/images/GitHub_Graphs_Network.png)

You'll note from the image that the current head is Milestone-2.  The head branch will continuously change.  The most surefire way to find it is to ask a current developer.  Why isn't the head `gh-pages`?  It's because `gh-pages` is the branch reserved for the Project Webpage.  You won't find any actual application source code in that branch.

Once you've found the current head, you should create your own private development branch.  This allows you to commit your work into GitHub periodically (for backups, as a save point, etc.) without breaking the mainline branch.  When you're done and everything is tested, merge your branch into the mainline.

Let's get started:
  1. Switch to the head branch.
     
     `git checkout Milestone-2`

  2. Create your development branch.
    ```
git branch newRoutineFields
git checkout newRoutineFields
    ```
![Image of branch](https://github.com/PlayWithMagic/PlayWithMagic.org/raw/master/doc/images/GitHub_New_Branch.png)

  3. Start with a clean slate.  From the command line, in the PlayWithMagic root directory:

    `$ activator clean`

  4. Test the state of the software

    `$ activator test`

  5. Check the code style

![Checkstyle](https://github.com/PlayWithMagic/PlayWithMagic.org/raw/master/doc/images/Checkstyle.png)

### The Design
For this tutorial, we'll be implementing issue [#86 "Routine Design Thoughts"](https://github.com/PlayWithMagic/PlayWithMagic.org/issues/86).  

It's best practice to document as much of the design intent in GitHub's Issue Tracker.

To implement this change, you will get into three areas:
  * Add a field to the model (stores data in the database)
  * Add a field to the view (used to display and edit data on web pages)
  * Add a field to tests

### The Model
Open `app/models/Routine.java` and add a private String:
```
@Column(length = GlobalDbInfo.MAX_MULTILINE_TEXT_LENGTH) private String inspiration;        /* What was the inspiration for this routine. */
*/
```

Next, add a Getter and Setter for each new field.  Here's a sample:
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

When you're done, run Checkstyle on the file to make sure everything's good.


### The HTML Form Backing Class
One would think that HTML forms are easy...  They are, generally easy to _use_, but they can be tricky to program.  The important thing to remember with HTML forms is that the data that flows in/out of the fields are strings.  Dates, integers, multi-line text fields, etc., are all strings.  HTML form backing classes translate data stored in the model to/from HTML strings/forms.

Open `app/views/formdata/RoutineFormData.java`

One neat thing about the Play framework is the ability to do rudimentary front-end validation in the backing class.  For example, note the use of the @Required and @MaxLength modifiers.  These will automatically validate the HTML form data for you.  It's much better to do it in the front-end.  If the database rejects a record later, it would generate a cryptic error message and data may be lost.

The other thing about HTML form backing classes is that the fields are public.  Normally, this is indicative of sloppy programming (it would be if this were a model class, for example).  However, Play requires direct access to the fields.  Because this is simply a backing class, it's OK.

Here's an example of a backing class field:
```
/**
 * What was the inspiration for this routine.
 */
@MaxLength(value = GlobalDbInfo.MAX_LONG_TEXT_LENGTH,
  message = "This must be really inspiring.  Unfortunately, this field can't be more than " 
            + GlobalDbInfo.MAX_LONG_TEXT_LENGTH + " characters.")
public String inspiration;        /* What was the inspiration for this routine. */  
```

There is another method (it's actually a constructor) `RoutineFormData(Routine routine)` that needs some work.  This constructor populates data from a Routine model object into the backing class.  You need to add the new field here.
```
  public RoutineFormData(Routine routine) {
    id = routine.getId();
    name = routine.getName();
  ...stuff deleted...
    inspiration = routine.getInspiration();
  }
```

### The database
Now that we've populated the backing class from a Routine object, it's time to do the reverse... populate a Routine object _from_ the backing class.

Open `app/models/RoutineDB.java`... in a method called `addRoutines` you'll add this:
```
public static long addRoutines(RoutineFormData routineForm) {
  ...stuff deleted...
  routine.setInspiration(routineForm.inspiration);
```

Later in the class, you'll find another method called `initTemplate()` and you should add the field.
```
routine.setInspiration("");
```

### Checkpoint
Now is a good time to:
  * Save your work
  * Run Checkstyle
  * Run your unit tests `$ activator test`
  * Commit your work to GitHub

### Finally:  Web Pages
Every field is different, but in this case there are two web pages that should contain this field:
  * `app\views\EditRoutine.scala.html`
  * `app\views\ViewRoutine.scala.html`

You'll note that these files are not Java files and they are not HTML files.  They are Scala files.  Scala tries to take the best of both HTML and Java and mix the two.  Most of the file is HTML.  Anything behind an @ symbol is Java-ish.  It's not important to become an expert in Scala.  There's plenty of examples you can copy-and-paste from, so just dig in and have fun with it.

Start with `EditRoutine.scala.html` and add the new field:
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
  </div>
</div>
```
After adding the fields, fire up the application with `$ activator run`, browse to `http:\\localhost:9000` and add a routine through the front-end.  Do some testing to make sure the data you input gets saved into the model and is available to edit.  Also make sure the edits actually update the data.

Next, add field to `ViewRoutine.scala.html`
```
<h3>Inspiration</h3>
<p>@routine.getInspiration</p>
```
...and then test this.

### Update the Unit Tests
It's great that you've added the new fields.  Although it's fully functional, you're not done yet.  You need to update a unit test to make sure future developers don't break your new code.

Unit tests have something similar to a backing class.  The tests have 'scaffolding' that puts data into HTML fields and makes sure the data gets saved.

In `test/tests/pages/EditRoutinePage.java`, edit a method called `submitForm`:
```
fill("#inspiration").with(routine.getInspiration());
```
...and another method called `testContents`:
```
assertThat(browser.pageSource()).contains(routine.getInspiration());
```

With the scaffolding in place, it's time to perform the tests.  In `test/tests/BasicRoutineTests.java`, find the constructor called BasicRoutineTests:
```
routine1.setInspiration("Test Inspiration");
```
and
```
routine2.setInspiration("Test Inspiration 02");
```

`routine1` contains the Routine's data when its originally added to the application.  `routine2` contains data that the Routine gets changed to.

Re-test the application
```
$ activator test
```

### Wrapping up
After you've made your changes and everything is working great it's time to close out the issue.  Every new feature is different, but some things to consider are:
  * There's a label in the Issues database called `Perpetual`.  Use it as a development/deployment checklist.
  * Update any documentation on the website that may have been affected by this new feature.
  * Before committing the change, review the changes in the source code and look for:
    - Any test/debugging code you accidentally left in
    - Verify the changes are your intended changes
  * When you commit the change, try to add the issue number.  For example:
![Commit](https://github.com/PlayWithMagic/PlayWithMagic.org/raw/master/doc/images/GitHub_Commit.png)

### Deployment
Deploying the new change to Heroku is outside the scope of this tutorial.

Thank you for reading this tutorial.  We hope you found it helpful.  We're looking forward to seeing what gets added in the future.

### Summary
File                                      |Change
------------------------------------------|---------------------------------------------------------------
`app/models/Routine.java`                 | Add private field to the model.  Add getters and setters. 
`app/views/formdata/RoutineFormData.java` | Add public field to the HTML form backing class.  Add validation.  Populate backing class from Routine.
`app/models/RoutineDB.java`               | Populate Routine from backing class.  Mixup an initial data template.
`app/views/EditRoutine.scala.java`        | Add field to the Edit page.
`app/views/ViewRoutine.scala.java`        | Add field to the View page.
`test/tests/pages/EditRoutinePage.java`   | Add field to the test scaffolding.
`test/tests/BasicRoutineTests.java`       | Add test data for the new field.