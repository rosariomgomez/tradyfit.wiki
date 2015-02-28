# Things to remember

## Installation problems
#### Werkzeug Version 0.10 package  
It has numerous changes into the reloader. One change is that a default polling reloader is used. When I run the server, instead of saying "Restarting with reloader" it said "Restarting with stat" and then it crashed. I rolled back to previous version and fixed the problem.
More info on [this SO thread](http://stackoverflow.com/questions/28241989/flask-app-restarting-with-stat)

#### Ubuntu trusty (VM provided by Udacity)/precise (VM that runs in drone.io)/ pg_config.sh and requirements.txt
I had some dependencies problems after installing SQLAlchemy-Searchable.  
The default VM config provided by Udacity installed python-sqlalchemy via `apt-get install`.  
`python-sqlalchemy` package version for Ubuntu trusty and precise, doesn't contain a [module named "annotation"](http://packages.ubuntu.com/precise/all/python-sqlalchemy/filelist) that is a dependency for `sqlalchemy_utils` (which is a dependency for `sqlalchemy_searchable`) and for instance [the build in drone.io failed](https://drone.io/github.com/rosariomgomez/tradyfit/19).  
I fixed it installing SQLAlchemy via pip install instead of apt-get (added to requirements.txt and removed from pg_config.sh).