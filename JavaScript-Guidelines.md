## Code style/basic mistakes

Use [eslint](http://eslint.org/) (there are plugins for IDEs) with the provided `.eslintrc.yml` file (should be automatic).

## Naming of stuff

 * Use `evt` for the DOM event parameter in handlers;
 * Use `self` instead of `this` if `self` is already defined in the current scope;
 * Use the prefix `$` for variables containing jQuery objects (example: `var $author = self.find('#author')`)