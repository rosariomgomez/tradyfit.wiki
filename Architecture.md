## Database model

![DB schema](https://github.com/rosariomgomez/tradyfit/blob/master/wiki_images/tradyfit_db_model.png)

## Search engine for items (Full text indexing)
Implemented via [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.org/en/latest/index.html). 

Why?
- It can be neatly integrated into Flask-SQLAlchemy using SearchQueryMixin class. It makes use of PostgreSQL built-in TSVectorType class to vectorize string columns and create the search vectors.

Important notes:
 - Followed documentation for [Flask-SQLAlchemy integration](https://sqlalchemy-searchable.readthedocs.org/en/latest/integrations.html)
 - Modified generated migration script to update the [search triggers](https://sqlalchemy-searchable.readthedocs.org/en/latest/alembic_migrations.html). Check the [applied migration script]() for reference.

Pitfalls:  
I did a first implementation using Whoosh via [Flask-WhooshAlchemy](https://pythonhosted.org/Flask-WhooshAlchemy/). Problem: it stores the indices in files, so not compatible with Heroku deployment restrictions for accessing the filesystem.