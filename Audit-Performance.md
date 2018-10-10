The Todos app is tested using browser's developer tools.

## Audit Test Results

Chrome DevTools is used for testing.

General results of audit test:

> ![Statistics](https://github.com/bskscmn/todolist_docs/blob/master/documents/statisticsTodos.jpg?raw=true)

### Detailed look for performance results:

According to de audit report performance of our app is 96%;

First Contentful Paint (2.190 ms) and First Meaningful Paint (2.190 ms) appear fastly but Speed Index (2.810 ms),First CPU Idle (2.190 ms) and Time to Interactive (2.190 ms) values show that app is fast enough.

Only advice can be **eliminating render-blocking resources** which are blocking the first paint of the page. Delivering critical JS/CSS inline and deferring all non-critical JS/styles help to approve the performance.

Detailed performans results are shown in screenshots.

> ![Performance](https://github.com/bskscmn/todolist_docs/blob/master/documents/performanceTodos.jpg?raw=true)

> ![PerformanceGraphs](https://github.com/bskscmn/todolist_docs/blob/master/documents/performanceGraphTodos.jpg?raw=true)

### General look for other audit test results

Progressive Web App ratio is 38%. App needs to become responsive to use easier on mobile phones.

Accesibility is 58%. The page needs to be approved labeling form elements and to be improved color contrast ratio.

Best Practices is 87%. Can be improved by serving all resources over HTTP/2 and clearing errors on console.

SEO is 67%. Can be improved by choosing legible font sizes and adding meta tags.


