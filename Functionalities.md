## Mystery boxes:

One of the main features of the app is the inclusion of mystery boxes, each containing a selection of different products. These boxes add an element of surprise and appeal to the store, as users purchase a package whose contents vary, offering a different experience from traditional shopping.

Code:

The functionality is in the mistery_boxes app folder, spread across several functions and files, such as models.py, views.py, and forms.py.

## Cart:

The system has a dynamic shopping cart where users can add the products they wish to purchase. Once in the cart, they can remove items or update quantities, and the system automatically recalculates the subtotal and total purchase amount. This feature makes it easy to manage purchases before proceeding to checkout.

Code:

The functionality is in the orders app folder, just as the previous functionality is implemented in the views.py, models.py, and services.py files.

## Filters in catalog:

The app features a well-organized, easy-to-browse product catalog. Users can filter items according to specific criteria (such as price, availability, or product type), allowing them to quickly find what they are looking for without having to scroll through the entire product list.

Code:

The functionality is in the app catalog folder, in the forms.py file.

The function starts on line 29 of this file.

## Option to change the language:

The application includes an internationalization (i18n) system that allows users to change the interface language according to their preferences. This improves accessibility and user experience, as people from different regions can browse, read product descriptions, and make purchases in the language they feel most comfortable with.

Code:

This functionality is already implemented in Django. You just need to activate it in settings.py, then compile, and this will generate a django.po file in the locale/es/LC_MESSAGES folder. 