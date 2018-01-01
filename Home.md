# Introduction

DocBox is a fork of the ColdDoc project originally created by Mark Mandel.  DocBox supports all the features ColdDoc once had and more.  DocBox supports the ability to create documentation from CFC metadata into not only HTML formats but also UML format.  The HTML docs are based on [Javadoc](http://java.sun.com/j2se/javadoc/) but for CFCs.

## Issues + Feedback
Please use our Jira instance to submit any issues or feedback: https://ortussolutions.atlassian.net/projects/DOCBOX

## Introduction
1. [[Installation Instructions]]
2. [API Documentation](http://ortus-solutions.github.com/DocBox/docs/)

## CommandBox Usage
If you have installed DocBox in CommandBox, then the command has all the help you need to use DocBox.  Just type `docbox generate help` so you can see all the needed documentation for running the command.  

## Execution

To begin you will instantiate an instance of the `DocBox` generator class with a `strategy` and `properties` for the strategy. 

### Strategy

The `strategy` argument is a string containing the path to the strategy you would like to use or an instance of a strategy object which should inherit from `docbox.strategy.AbstractTemplateStrategy`.  A strategy controls the output format of the documentation. For example, a custom strategy could be used to generate documentation in JSON, Markdown, or [APIBlueprint](https://apiblueprint.org) format.

### Properties

The `properties` argument is a struct of configuration data a strategy requires in order to function.  Please see the strategies below for further insight.

```js
// create with custom strategy found at class.path
docbox = new DocBox( strategy="class.path", properties={} );

// create with default strategy
docbox = new DocBox( properties = { 
    projectTitle="My Docs", 
    outputDir="#expandPath( '/docs' )#"
});
```

> **Note:** If you don't specify a strategy, the default of `docbox.strategy.api.HTMLAPIStrategy` will be used.

#### Generating Docs
To generate the documentation you will then execute the `generate()` method on the **DocBox** object and pass in the following parameters:

* `source` : A path to the source location or an array of structs of locations that must have a `dir` and `mapping` key on it.
* `mapping` : The base mapping for the folder source. Used only if `source` is a string path
* `excludes` : A regular expression that will be evaluated against all CFCs sent for documentation.  If the regex matches the CFC name and path then the CFC will be excluded from documentation.


```js
// Simple path+mapping
docbox.generate( source="/my/path", mapping="coldbox" );

// Source+mapping and exclusions
docbox.generate(
    source  = "#expandPath( '/docbox' )#",
    mapping = "coldbox",
    excludes = "tests"
);

// An array of source
docBox.generate(
    source = [
        { dir="/path", mapping="myMapping" },
        { dir="/path2", mapping="myMapping2" }
    ]
);

```

Each strategy will most likely require an output directory or file. So make sure you pass it via the strategy properties.  Once the generation finalizes you can see your docs in those locations.

### HTML API Strategy
1. [[Generate HTML API Documentation]]

### Eclipse UML2 Tools Strategy
1. [[Generate Eclipse UML2 files]]

## Custom Annotations
1. [[List of Custom Annotations]]

## Contribution
1. [[How to Contribute]]

## Support
Support can be found through the [Google Group](https://groups.google.com/a/ortussolutions.com/forum/#!forum/docbox). Please post comments, questions and feedback there.