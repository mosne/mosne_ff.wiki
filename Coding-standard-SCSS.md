### CSS stylelint 
#### VScode plugin
Install the following plugins:
* [stylelint](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint)

configure VScode adding:

```bash
    "editor.formatOnPaste": true,
    "stylelint.packageManager": "yarn",
    "stylelint.configOverrides": {},
    "editor.codeActionsOnSave": {
        "source.fixAll.stylelint": true
    }
```

In disperate cases you can disable stylelint using:
```scss
/* stylelint-disable */
a {}
/* stylelint-enable */
```
or
```scss
/* stylelint-disable-line */
a {}
```