# Linters
Linters are software that analyze code to check for errors, bad syntax and other risky things in code. Most linters are highly customizable so that you can still let it ignore given errors that don't influence the end result or it ignores your own stylistic choices in code that don't follow standards.

## ESLint
This is a linter made for JavaScript, you can customize the settings in the .eslintrc.js file which is located in the root directory of the project.

Example of code for changing settings:
```
{
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["error", "double"]
    }
}
```

I just installed ESLint and tried it on my index.js file, it found 5 errors and most were essential to my code and used external files, but there was one "path" variable at the top that I didn't use yet.

## Formatters
Formatters are mostly used for setting code right. So if there's a wrong indent, there's a space missing or a space too much it adds/removes these to make it look more clear for most programmers.

HTML before format:
```
<div>
<p>text
</p></div>
```

HTML after format:
```
<div>
    <p>text</p>
</div>
```
I use CSS Formatter for my CSS, this is an Extension for VS Code. For HTML and JS I use the default VS Code formatter.

## Resources
Getting Started with ESLint. (n.d.). ESLint - Pluggable JavaScript Linter. Retrieved 11 March 2021, from https://eslint.org/docs/user-guide/getting-started