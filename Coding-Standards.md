## Overview

To maintain consistency and readability across all files, we adopted the conventions outlined in the [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html). We emphasize below some general conventions we adopted, but for other cases and further details please refer to the Google Style Guide.

## General Conventions

* Variables should be declared **const** or **let** (avoid using **var** and globals).

* Indentation set at 2 spaces.

* URLs should all be lowercase and use dash separators.

* Keep line lengths to 100 characters maximum.

* Use asynchronous methods whenever possible (all methods that call the database should be declared asynchronously)

* Always wrap **async-await** functions in **try-catch** blocks.

* Function names should start with a lowercase character and follow camel case.

* Avoid **for(;;)** loops, use **for...of** loops instead whenever possible.

* Use braces after every **if** statement, even if it's just one line.

* For readability use function declarations instead of function expressions when defining them.

## File Structure

* Database interaction should be done exclusively through models in the models directory.

* **router.js** should only have routing information, any business logic should be placed in the controllers.

* Test files and documentation should go in the appropriate Sprint folder, not in the **app** folder.

* Maintain the MVC design model, **ejs** & **HTML** files should go in the **views** directory, database models in the **models** directory, and business logic in the **controllers** directory.



