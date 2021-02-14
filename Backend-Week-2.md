# Backend Week 2

## Templating Engines
### Pug
Pug removes a lot of the `< >` around HTML tags. And I don't really like that, it's not clear anymore what is content and what is code. It looks like this:
`h1= title`

### Handlebars
Handlebars' syntax look like handlebars. You can write very short code with it, but it doesn't look like JS at all:
`<h1>{{title}}</h1>`


### EJS
I chose EJS, because it reminds me a lot of PHP's syntax. It was also the example given during class and I kind of went with the flow. In EJS you write javascript within the html like this:
`<h1><%= page.title %></h1>`