- How to comment multi-lines
  - Select lines
  - Hit `:` then type this in Vim's command line
```sh
'<,'>s/^/\/\/
```

`:[range]s/pattern/replacement/[flags]`

`s` means substitute (command for search and replace)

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
- [How to format PHP files with HTML in Neovim](https://github.com/kdaisho/Blog/wiki/How-to-format-PHP-files-with-HTML-in-Neovim)
