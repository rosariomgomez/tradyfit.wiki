# Things to remember

## Installation problems
- Werkzeug Version 0.10 package  
It has numerous changes into the reloader. One change is that a default polling reloader is used. When I run the server, instead of saying "Restarting with reloader" it said "Restarting with stat" and then it crashed. I rolled back to previous version and fixed the problem.
More info on [this SO thread](http://stackoverflow.com/questions/28241989/flask-app-restarting-with-stat)