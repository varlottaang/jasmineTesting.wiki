# Audit
### The audit was performed using Developer Tools in Google Chrome browser on macOS
[to-do-app](https://varlottaang.github.io/jasmineTesting/)

[http://todolistme.net/](http://todolistme.net/)

# To do app
### Score

![todo_img](https://github.com/varlottaang/jasmineTesting/blob/master/img/to-do-app.png)
* Performance **62**
* Progressive Web App **38**
* Accessibility **58**
* Best Practice **87**
* SEO **67**

The app performance is better than the concurrent website. The website loads only css and vanillaJS, without heavy fonts or styles. 
Performance can be improved by removing some render-blocking resources on base.css and index.css

JavaScript boot up time can be improved and time spent parsing and complied JS can be reduced with code splitting.

Another feature to improve could be HTTP requests. The app uses HTTP/1 and HTTP/2 can serve page's resources faster, and with less data moving over the wire.

# Todolistme
### Score
![listme_img](https://github.com/varlottaang/jasmineTesting/blob/master/img/todolistmeAudit.png)
* Performance **39**
* Progressive Web App **4**
* Accessibility **54**
* Best Practice **80**
* SEO **78**

The overall performance is worst than our app
The website is slower due to some issues.
[jQuery@2.2.4](https://snyk.io/vuln/npm:jquery?lh=2.2.4) highlights a flag and should be updated to the latest  jQuery version.

HTTP and HTTP/2 are not used. 
Webfonts takes time to load and while loading text is not visible.

JavaScript files can be minified or compressed to reduce loading time and a long chache lifetime could help to load png files.

A Viewport meta tag could be added to optimize the app for mobile screens.