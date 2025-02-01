- How to comment multi-lines
  - Select lines
  - Hit : then type
```sh
'<,'>s/^/\/\/
```
_s_: substitute (command for search and replace)

`:[range]s/pattern/replacement/[flags]`

The result would be:

From
```js
for (const f of firstPart) {
  console.log(f)
}
```
To
```js
// for (const f of firstPart) {
//  console.log(f)
// }
```

- [How to dynamically apply syntax highlights on vim](https://github.com/kdaisho/Blog/wiki/How-to-dynamically-apply-syntax-highlights-on-vim)

