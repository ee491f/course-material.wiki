Interact with a SQLite or PostgreSQL database using Django's ORM (refer to the "PostgreSQL Exercises" section: https://ee491f.github.io/course-material/#postgresql-exercises)

Reference Django Girls' tutorials: https://tutorial.djangogirls.org/en/django_models/

You can choose to update any of the following Django applications as the starting point for this exercise:
- The Django application from the "An Example Django Project in Containers" tutorial: https://medium.com/analytics-vidhya/an-example-django-project-in-containers-cc29121df310?sk=64d84594e93870c766548f79791db8bf
- The modified Django application from the "Django Exercises" section: https://ee491f.github.io/course-material/#postgresql-exercises
- The new Django application from the "Django Exercises": https://ee491f.github.io/course-material/#postgresql-exercises

---
Acceptance Criteria

- Update the Django application that you've chosen to have a Blog app with a Post model: https://tutorial.djangogirls.org/en/django_models/#creating-a-blog-post-model (Section "Creating a blog post model")
- Create and run migrations: https://tutorial.djangogirls.org/en/django_models/#create-tables-for-models-in-your-database (Section "Create tables for models in your database") to support the new `Post` model
- Add the pages to allow all of the CRUD operations for the `Post` model (e.g. creating a post: https://tutorial.djangogirls.org/en/django_orm/#create-object (Section "Create object"), reading posts: https://tutorial.djangogirls.org/en/django_orm/#all-objects (Section "All objects"), etc.)
- Add a page that displays a filtered list of posts: https://tutorial.djangogirls.org/en/django_orm/#filter-objects (Section "Filter objects"), e.g. all posts by a specific author, all posts with a keyword in its title, all published posts, all posts published within some timeframe, etc.
- Add a page that displays an ordered list of posts: https://tutorial.djangogirls.org/en/django_orm/#ordering-objects (Section "Ordering objects"), e.g. posts listed in ascending or descending order based on their title, author, published date, or some other attribute
- Add a page that displays a filtered and ordered list of posts: https://tutorial.djangogirls.org/en/django_orm/#complex-queries-through-method-chaining (Section "Complex queries through method-chaining"), e.g. posts filtered by title and ordered by author, filtered by author and ordered by published date, etc.
- Save your Django application to a GitHub repository
- Submit the link to your repository with the Django application that you updated to be able to search/query/filter data.