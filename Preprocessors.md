# Preprocessors

## Includes

For re-using html snippets you can use the preprocessor command include. The file /templates/persons2.html looks like this:

```html
{{each p in persons}}
	{{include: person}}
{{/each}}
```

And /templates/person.html has this content:

```html
<li>{{p.name}}, address: {{p.address}}</li>
```

After preprocessing the include command the template looks like this:

```html
{{each p in persons}}
	<li>{{p.name}}, address: {{p.address}}</li>
{{/each}}
```

### Syntax in template

"{{include:" + SPACE + filename + "}}"

SPACE := 1 ' '

filename := name of the template file to be inserted, without path, without suffix,
syntax (RegEx): `[a-zA-Z0-9_][a-zA-Z0-9_ \./]*`

## Master templates

The master command works the other way round and it's good for using master templates. This is /templates/master.html:

```html
<html>
<head>
	<title>{{title}}</title>
</head>
<body>
	<header>{{title}}</header>
	{{content}}
	<footer>Copyright 2018 ...</footer>
</body>
</html>
```

This is /templates/index.html:

```html
{{master: master}}
<p>Hello to everybody.</p>
```

In the Java code you specify the index page and the index content will be inserted in the {{content}} placeholder in the specified master template.

```java
Template template = Template.createFromFile("index");
template.put("title", "Welcome!");
String html = template.render();
```

### Syntax in template

"{{master:" + SPACE + filename + "}}" + linebreak

linebreak := CR+LF | LF | CR

The command must be at the begin of the template file and must end with a line break. The master template file must contain
the special placeholder `{{content}}`.

## Comments

All comments will be removed during the preprocessing phase.

```html
{{-- this is a comment --}}
<h1>{{title}}</h1>
```

### Syntax in template

"{{--" + SPACE + comment + SPACE + "--}}"

comment := any text, spaces are everywhere allowed, commands are allowed, SPACE + "--}}" is not allowed inside
