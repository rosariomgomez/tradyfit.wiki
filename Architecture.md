# Database model

![DB schema](https://github.com/rosariomgomez/tradyfit/blob/master/wiki_images/tradyfit_db_model.png)

# Search engine for items
Implemented via [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.org/en/latest/index.html). 

Important notes:
 - Followed documentation for [Flask-SQLAlchemy integration](https://sqlalchemy-searchable.readthedocs.org/en/latest/integrations.html)
 - Modified generated migration script to update the [search triggers](https://sqlalchemy-searchable.readthedocs.org/en/latest/alembic_migrations.html). Check the [applied migration script]() for reference.