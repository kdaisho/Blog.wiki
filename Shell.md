- [Modify shell prompt](https://github.com/kdaisho/Blog/wiki/Modify-shell-prompt)
- [Generate word list](https://github.com/kdaisho/Blog/wiki/Generate-word-list)

### Generate word list

from
30000-50000
to
39999-59999

```sh
for i in {30000..39999}; do
  for j in {50000..59000}; do
    echo "$i-$j"
  done
done > combinations.txt
```

Output (100_000_000 lines of text)
```txt
30000-50000
30000-50001
...
39999-59998
39999-59999
```