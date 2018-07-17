## Casing
As typical with most Javascript applications, we use camel case - first letter of first word is lowercase, and the first letter of every word thereafter is uppercase.

e.g. example, or thisIsMyVariableName.

## Variable Naming
When forming a variable name, regardless of length, try to maintain this format: nounVerb (i.e. doThing). 

## Constants
Use the let keyword for variables who we know will change and const for variables we know will not.

e.g. const one = 1, or let result = someNumber * someOtherNumber

## Commenting
Methods should be commented with a brief description using the JSDoc style comments, which includes expected parameters. 

### Otherwise (or in any case, rather) refer to the airbnb style guide which is available here: https://github.com/airbnb/javascript

### Highly Recommended
Install the airbnb linter, which will watch for the correct style as you create and commit. A guide to the install and the package itself is available here: https://www.npmjs.com/package/eslint-config-airbnb. 
