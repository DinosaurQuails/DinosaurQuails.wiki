## Variable Naming
When forming a variable name, regardless of length, try to maintain this format: nounVerb (i.e. doThing). 

## const, let or var? 
If you know a variable will change or be reassigned, use **let**. 

For instance: 
`(let i = 0; i < someArr.length; i++)`

Otherwise, use **const**. If you attempt to reassign a constant variable, the debugger will let you (or a team member working with your code) know. 

Also, group them whenever possible for readability: 

`// bad`
`let i;`
`const items = getItems();`
`let dragonball;`
`const goSportsTeam = true;`
`let len;`


`// good`
`const goSportsTeam = true;`
`const items = getItems();`
`let dragonball;`
`let i;`
`let length; `

## Arrow Functions
`// bad`

`[1, 2, 3].map(number => {`
  `const nextNumber = number + 1;`
  `A string containing the ${nextNumber}.;`
`});`

`// good`

`[1, 2, 3].map(number => A string containing the ${number}.);`

## Highly Recommended
Install the airbnb linter, which will watch for the correct style as you create and commit. The package and a guide to it's installation are available here: https://www.npmjs.com/package/eslint-config-airbnb. 

### Otherwise (or in any case, rather) refer to the airbnb style guide which is available here: https://github.com/airbnb/javascript
