You might have seen something like this;

```js
const Button = styled.button`
  background: ${props => props.primary ? 'blue' : 'gray'};
  color: #fff;
  padding: 1rem;
`;
```

That can be done with tagged templates syntax. It's similar to a function declaration, but it comes without parenthesis.

```js
function format(strings, ...values) {
  let output = "";
  for (let i = 0; i < strings.length; i++) {
    output += strings[i]
    if (i < values.length) {
      if (typeof values[i] === 'number') {
        output += `<i>${values[i]}</i>`
      } else {
        output += `<b>${values[i]}</b>`
      }
    }
  }

  return output
}

let name = 'Maria'
let age = 30

format`Data: ${name} has been working since she was ${age}!`
// 'Data: <b>Maria</b> has been working since she was <i>30</i>!'
```

If you want to escape apostrophe `'` by doubling it `''`;

```js
function sql(strings, ...values) {
  return strings.reduce((result, string, i) => {
    let value = values[i - 1];
    if (typeof value === 'string') {
      value = `'${value.replace(/'/g, "''")}'`; // Escape single quotes
    }
    return result + value + string;
  });
}

const table = 'users';
const column = 'name';
const value = "O'Reilly";

sql`SELECT * FROM ${table} WHERE ${column} = ${value}`;
// SELECT * FROM 'users' WHERE 'name' = 'O''Reilly'
```