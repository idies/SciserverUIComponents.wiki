# The SciserverUIComponents project

Goal of this project is to develop reusable components, "widgets", for use in web UIs that provide access to server side SciServer components.
This includes JavaScript (JS) libraries that can authenticate through Keystone, or query a database published through CasJobs. 
It may include server side components in a variety of languages (Java/J2EE, C#/ASP.NET, ...) that can shield the frontend user from some of the more complex interactions such as "anonymous authentication". 

## JavaScript libraries
Most libraries assume use of jQuery.
We use/assume Bootstrap for UI components such as tabbed panes etc.

Our code is in several JS files in the js/ subfolder. Naming convention: sciserver.<component=name>.js

In some cases the functions take as parameter the ID of a UI component, generally assumed to be a <div>, into which results of the functions are displayed. 
### sciserver.keystone.js
Contains functions for logging in/out to/of keystone single-sign-on service.
Uses/assumes UI login button the label of which will switch form login -> logout and back.

### sciserver.casjobs.js
Contains functions for querying CasJobs backend in various modes.

###sciserver.tables.js
Uses the DataTables plugin for jQuery to lay out tabular query results in nice, active table.

### sciserver.python.js
Should maybe be renamed to sciserver.sciscropt.js.
Contains functions for sending python scripts to SciScript backend in both synchronous and asynchronous mode. Also has functions for querying the status of jobs identified by their jobId. 