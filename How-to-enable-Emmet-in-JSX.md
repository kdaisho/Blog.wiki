
* `Shift + P` to open User Settings
* Type `json` in the search field
* Click `Edit in settings.json`

A. Make sure you have this.
```js
"emmet.includeLanguages": {
  "javascript": "javascriptreact"
}
```

B. And that doesn't work, add this.
```js
"files.associations": { "*.js": "javascriptreact" },
```

For my case, I needed to add B as well as A. (You can add A through the setting with GUI though)
