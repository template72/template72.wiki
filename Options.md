# Real world use cases and all options

This page describes how a result is generated, how you can use the template engine for simple cases, how you use the template engine in real world scenarios, how the compiler, loader and preprocessor works and how you can change the template syntax.

## Introduction

template72 often uses the fluent API style and Builder. You do not have to extend classes.

To get from the template to the finished generated file the following steps are necessary:

1. Load template file
2. Compile tempalate file
3. Provide data
4. Render: insert data into the template

These steps are implemented by the following classes:

1. TemplateLoader
2. TemplateCompiler (using TemplateSyntax, TemplateLoader and TemplatePreprocessor)
3. DataMap
4. CompiledTemplate

In practice, you can just use the Template class for it. In real world scenarios, you will usually use the CompiledTemplates class. There now follows a description of these classes and thus the configuration options.

# Template file

The template exists either as a so-called resource (file in JAR) or as a String.

As a resource the file has to be in the folder [project]/src/main/resources/templates according to Convention over Configuration and has the file extension '.html'.

How to change this preference or get templates from other sources is discussed later.

# Template class

The Template object can be created with `Template.createFromFile(resource)`
or `Template.createFromString(template)`. Then you can add the data by any number of calls of

* `put(name, string|boolean)`,
* `list(name)` and
* `map(name)`

The processing is completed with `render()` and the result drops out.

That's easy and goes in one line:

```java
String html = Template.createFromFile("index").put("message", "hello").render();
```

# CompiledTemplates (real world)

In practice, templates are needed again and again. With an instance of the class CompiledTemplates you can hold these templates, whereby each template file is loaded only once and every given template is compiled only once.

```java
// app init:
templates = new CompiledTemplates("page1", "page2", "page3");

// in an action:
DataMap model = new DataMap();
// fill model ...
String html = templates.render("page2", model);
```

So in the CompiledTemplates constructor you have to specify all templates that you want to render later.

## Development mode

In the CompiledTemplates constructor you can also specify whether the engine should run in development mode. In this mode every template is loaded every time from disc. Nothing will be cached.

# TemplateCompiler

The TemplateCompiler transfers a template file into a compiled template: CompiledTemplate

```java
TemplateCompiler compiler = new TemplateCompiler(...);
CompiledTemplate template = compiler.compileFile(filename);
IDataMap model = ...
String html = template.render(model);
```

On a CompiledTemplate object, render() can be called as often as required using IDataMap to get the result. The result is always a String. File storage and streaming are not supported.

For compilation the compiler needs the TemplateSyntax and optionally a loader and optional preprocessors. These three object types are summarized in the TemplateCompilerContext.

# TemplateCompilerBuilder

The creation of a TemplateCompiler is comfortable with the TemplateCompilerBuilder.

```java
TemplateCompiler compiler = new TemplateCompilerBuilder()
    .withSyntax(syntax)
    .withLoader(loader)
    .withPreprocessor(preprocessor)
    .build();
```

The following is a description of **common use cases**.

## Specify tags

```java
TemplateCompiler compiler = new TemplateCompilerBuilder()
    .withSyntax("[[", "]]")
    .build();
```

Hiermit werden die Tags von {{...}} auf [[...]] umgestellt.
Man kann so den TemplateSyntax nach seinen eigenen Vorlieben anpassen -
oder es ist bspw. auch hilfreich wenn man Templates schreiben möchte, mit denen man wiederum (template72) Templates erzeugen möchte. Weitere Syntax-Einstellungen werden weiter unten beschrieben.

This switches the tags from {{...}} to [[...]].
You can customize the TemplateSyntax according to your own preferences.
Changing the syntax is also helpful if you want to generate (template72) templates. Further syntax settings are described below.

## Specify path and file extension

```java
TemplateCompiler compiler = new TemplateCompilerBuilder()
    .withLoader("/", "")
    .build();
```

To change the default "/templates/" + ".html" to "/" + "". This setting is e.g. useful if you want to specify path and file extension everywhere. To access resources, the path must be at least "/"; so never "".

## Templates are only available as a String

```java
TemplateCompiler compiler = new TemplateCompilerBuilder()
    .withoutLoader()
    .build();
```

So no TemplateLoader is used. It also means that the include and master commands are not supported.

## No preprocessing

```java
TemplateCompiler compiler = new TemplateCompilerBuilder()
    .withoutPreprocessing()
    .build();
```

If you do not want to use include, master, or comments in templates, you can remove this functionality in this way. The compilation gets a bit faster.

# TemplateSyntax

The TemplateSyntax interface defines the template syntax and is used by the TemplateCompiler and TemplatePreprocessor.

TemplateSyntaxBuilder can be used to comfortably create a TemplateSyntax object.

```java
TemplateSyntax syntax = new TemplateSyntaxBuilder()
    .withFieldSeparator("->")
    .withNotPrefix("!")
    .build();
```

This example changes the field separator from "." on "->"
and the NOT prefix for the IF statement from the more understandable "not " to the more Java typical "!".

If you want to change the Each command, it might look something like this:

```java
TemplateSyntax syntax = new TemplateSyntaxBuilder()
    .withEachPattern(Pattern.compile("for ([a-z]+) : ([a-z\.]+)")
    .withEndEach("/for")
    .build();
```

Instead of `{{each var in obj.list}} ... {{/each}}` you must write:
`{{for var : obj.list}} ... {{/for}}`

# TemplateLoader

ResourceTemplateLoader is used to load resources. The prefix (path) and postfix (file extension) can be specified as parameters.

TemplateFileCache is a TemplateLoader wrapper. CompiledTemplates uses this wrapper to cache the loading of template files.

# TemplatePreprocessor

There is a TemplatePreprocessor class for include, master, and comments, respectively. These classes are nested together and work together. For example, a file loaded by the master command may contain an include, with the include file again containing a comment.

The preprocessor result is a new template. All DataMap data refer to this template. Unlike Watertemplate, there is no assignment of a template file to a template class or an IDataMap. The IDataMap must therefore also supply the data that is used in the master template or in the include file.

For further description see [Preprocessors](preprocessors).
