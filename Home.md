Welcome to the tJDBCUniqRow wiki!

First let's get the legal stuff out of the way.

I released this under a [Apache 2.0 license](https://github.com/rjptegelaar/tJDBCUniqRow/blob/master/LICENSE).

Now the important stuff. What does this component do and why would you use this component? The answer is very simple, You want to process the same dataset, with multiple jobs in parallel spread over multiple machines, but you don't want to process the rows more than once. Normally you would tackle this using the idempotent consumer in the ESB, but that might be a bit technical for some people. So I created this component that uses a database and standard Talend components. The component registers the rows in the database by a unique ID, and if the row is processed a second time, it is filtered out. Very easy to use!
