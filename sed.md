This line fetch a page from Moby Dick (license free), then replace (substitute) whitespace with a newline globally

## For GNU/Linux
```sh
curl -s https://www.gutenberg.org/cache/epub/2701/pg2701.txt | sed -r 's/\s+/\n/g'
```
###### Flags
- _-s: silently_
- _-r: interpret regular expressions as extended_
- _g: globally_

##### Explanation of `s/\s+/\n/g`

- First Slash (/): Starts the pattern (what you want to search for).
- `\s+`: The pattern itself, which matches one or more whitespace characters.
  - `\s`: Matches any whitespace character (spaces, tabs, newlines, etc.).
  - `+`: Matches one or more occurrences of the preceding element `\s`.
- Second Slash `/`: Ends the pattern and starts the replacement part.
- Replacement `\n`: Specifies what to replace the pattern with (a newline character, in this case).
- Third Slash `/`: Ends the replacement part.

Disclaimer: Above command works on GNU/Linux, not on BSD (macOS) 😞

## For BSD

```sh
curl -s https://www.gutenberg.org/cache/epub/2701/pg2701.txt | sed -E 's/[[:space:]]+/\'$'\n''/g' | grep -i whale | wc -l
```
###### Flags
- _-E: interpret regular expressions as extended, same as -r with the command for GNU_
- _-l: (word count by) lines_

