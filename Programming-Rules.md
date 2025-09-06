The programming rules we are going to use are as follows:

### 1. Rules for routes (urls.py)

* Every route must be associated with a valid and documented view.

* Routes must be clear and semantic, avoiding generic names such as /test or /temp.

* Related routes must be grouped into urls.py files specific to each application, and then included in the project's main urls.py file.

* Whenever possible, routes should be named using the name attribute to facilitate reuse in templates and redirects.

### 2. Rules for views (views.py)

* All views must extend, where appropriate, Django's generic classes (e.g., ListView, DetailView, CreateView) to encourage code reuse.

* If functions are used, they should be kept simple, with a single responsibility.

* Business logic should not be included in views; their main function is to coordinate models and templates.

### 3. Rules for models (models.py)

* Each model should clearly represent an entity from the project domain.

* Model names should be singular and in CamelCase (e.g., MysteryBox, Order).

* All models must implement the __str__ method to facilitate their identification in the Django administrator.

* Relationships (ForeignKey, ManyToMany, OneToOne) must be used explicitly and documented.

* Models must not contain presentation logic; only logic related to the data structure or methods that act directly on them.

### 4. Rules for templates

* All templates must be written in valid HTML.

* The main template will be base.html, from which all other templates must inherit.

* Blocks ({% block content %}, {% block title %}) will be used to maintain a flexible and orderly structure.

* Complex logic within templates should be avoided (e.g., excessive nested loops or extensive conditionals).

### 5. Rules for forms

* Whenever possible, forms should be implemented using forms.py instead of writing them directly in the views.

* Forms must include validations on both the frontend and backend.

* All forms should display clear error messages to the user.

### 6. General rules

* All code should follow the PEP8 style guide.

* Relevant functions, classes, and methods should be documented with docstrings.

* Error and exception handling should be handled correctly, avoiding generic messages.

* The system should be modular: avoid mixing responsibilities in a Django application that can be separated into other apps.