## Index
1. [Search engine for items (Full text indexing)](https://github.com/rosariomgomez/tradyfit/wiki/Architecture#search-engine-for-items-full-text-indexing)
2. [External services](https://github.com/rosariomgomez/tradyfit/wiki/Architecture#external-services)  
  2.1. [Facebook login](https://github.com/rosariomgomez/tradyfit/wiki/Architecture#facebook-login)  
  2.2. [Amazon S3](https://github.com/rosariomgomez/tradyfit/wiki/Architecture#amazon-s3)  


## Search engine for items (Full text indexing)
Implemented via [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.org/en/latest/index.html).  

#### Why?
It can be neatly integrated into Flask-SQLAlchemy using SearchQueryMixin class. It makes use of PostgreSQL built-in TSVectorType class to vectorize string columns and create the search vectors.

#### How to perform a search:  
SearchQueryMixin provides the search method for ItemQuery. You can chain calls just like when using query filter calls. Here we search for the first 50 items that contain the word ‘ball’ ordered by creation time.  
`Item.query.search('ball').order_by(Item.timestamp.desc()).limit(50).all()`

#### Important notes:
 - Followed documentation for [Flask-SQLAlchemy integration](https://sqlalchemy-searchable.readthedocs.org/en/latest/integrations.html)
 - Modified generated migration script to update the [search triggers](https://sqlalchemy-searchable.readthedocs.org/en/latest/alembic_migrations.html). Check the [applied migration script]() for reference.  

#### Pitfalls:  
I did a first implementation using Whoosh via [Flask-WhooshAlchemy](https://pythonhosted.org/Flask-WhooshAlchemy/).   
Problem: it stores the indices in files, so not compatible with Heroku deployment restrictions for accessing the filesystem.

## External services
### Facebook login
### Amazon S3
Amazon S3 is a popular and reliable storage option for storing files. I will use it to store user avatars and product images. Details on how to configure it [here].  (https://github.com/rosariomgomez/tradyfit/wiki/Notes#amazon-s3-configuration)
- I use [boto](https://github.com/boto/boto) Python library for handling the S3 upload.