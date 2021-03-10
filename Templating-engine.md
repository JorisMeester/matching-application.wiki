# Templating engine
Templating engines are software that grabs templates, content pages and datamodels to merge them into one file that is then sent to the client. With this you don't have to make a different html file for every single product in a webshop, but you can simply create one template file that inserts the product data from the database one the spots where you ask for that data. You also don't have to copy a `<head>` over with the same data for every page, just create a "head" partial view (reused part of code for the view).

## Templating engines for node.js:

### Pug
Pug removes a lot of the `< >` around HTML tags and I don't really like that. It's not clear anymore what is content and what is code. It looks like this:

`h1= title`

### Handlebars
Handlebars' syntax look like handlebars. You can write very short code with it, but it doesn't look like JS at all:

`<h1>{{title}}</h1>`

### EJS
I chose EJS for my project, because it reminds me a lot of PHP's syntax. It was also the example given during class and I kind of went with the flow. In EJS you write javascript within the html like this:

`<h1><%= page.title %></h1>`

### Resources

Introduction | Handlebars. (n.d.). Handlebars. Retrieved 10 March 2021, from https://handlebarsjs.com/guide/

Attributes – Pug. (n.d.). Pug. Retrieved 10 March 2021, from https://pugjs.org/language/attributes.html

EJS -- Embedded JavaScript templates. (n.d.). EJS. Retrieved 10 March 2021, from https://ejs.co/