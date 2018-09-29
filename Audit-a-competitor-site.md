The TodoListMe (http://todolistme.net) website's performance is tested using browser's developer tools.

> ![todoListMe](https://github.com/bskscmn/todolist_docs/blob/master/documents/todoListMe.jpg?raw=true)

TodoListMe website has similar funtionality with our website but also it provides other functionality which our site does not.

### Common features:

* adding new task
* editing and deleting the task
* setting as complete when it is finished.
* Storing the tasks locally

### Additional features:

* Ordering, grouping by date
* Creating multiple todo lists in different categories
* Storing the tasks locally and also syncronising them across multiple devices creating account 
* Documentation pages (Help/About, Philosophy, Contact, Blog, Updates)
* Reset Lists
* Backups
* Mobile version
* Advertisement panel for Google Add Services. 
* Social media links

## Audit Test Results

Chrome DevTools is used for testing.

General results of audit test:

> ![Statistics](https://github.com/bskscmn/todolist_docs/blob/master/documents/statistics.jpg?raw=true)

### Detailed look for performance results:

According to de audit report;

First Contentful Paint (1.740 ms) and First Meaningful Paint (2.660 ms) appear fastly but Speed Index (6.600 ms),First CPU Idle (11.170 ms) and Time to Interactive (12.580 ms) values need to be improved.
Loading javascript files is the most time consuming activity. Files needed to be minified and compressed.
Another thing whih affects the performance is advertisement section from Google Add Services which is loading before loading of tasks from storage.

Detailed performans results are shown in screenshots.

> ![Performance](https://github.com/bskscmn/todolist_docs/blob/master/documents/performance.jpg?raw=true)

> ![PerformanceGraphs](https://github.com/bskscmn/todolist_docs/blob/master/documents/performanceGraph.jpg?raw=true)

*Frame started loading at 2.79s | DOMContentLoaded event at 3.65s | Load event at 5.61s*

### General look for other audit test results

Progressive Web App ratio is 4%. Page is not responsive and not easy to use in mobile phones but it has mobile version
as it is seen on footer.

Accesibility is 47%. The page needs to be approved labeling form elements, using lang, alt, id attributes and to be improved color contrast ratio.

Best Practices is 73%. Can be improved by using https, serving all resources over HTTP/2.

SEO is 78%. Only warnings in audit report are viewport meta tag and illegible font sizes. 

