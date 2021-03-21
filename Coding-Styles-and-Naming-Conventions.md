## Style Guide

The base style guid this project follows is the PEP8 format which can be found here https://www.python.org/dev/peps/pep-0008/. We then override any of the styles with the Google Python Style Guide found here https://google.github.io/styleguide/pyguide.html. The third layer is an autoformating package called `black` which is an opinionated autoformatter that will take care of making sure all our code follows the basic conventions. The reason for multiple layers is an autoformatter will only cover relatively basic styling and a document based guide the developers can follow is then needed as a reference for general development.

It is important to note the hierarchy as there are some conflicting rules between the different style guides and packages.

`PEP8 -> Google Python Style Guide -> black`

## Naming conventions

We follow the naming conventions in the Google Python Style Guide seen here https://google.github.io/styleguide/pyguide.html#316-naming

The architecture of our project then uses the naming conventions to establish certain directories and file / module names in order to make navigation and additions easy. Some examples are controllers are found inside the `./app/controllers` directory and then a corresponding controller would be called `auth_controller.py`

For our CSS classes and ids we follow BEM http://getbem.com/introduction/ which allows us to organize our css, keep names descriptive, and reduce name space pollution.