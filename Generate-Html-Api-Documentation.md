The HTML API Strategy is used to create documentation based on [Javadoc](http://java.sun.com/j2se/javadoc/) for CFCs.  It does not fully support all of JavaDoc's features, but hopefully we will soon.

# Instantiate DocBox
Begin by creating an instance of `DocBox` and using the `strategy` argument with a value of `docbox.strategy.api.HTMLAPIStrategy` or no `strategy` argument.  The default strategy is the HTML API strategy.

## Properties
The following are the properties for this strategy:

* `projectTitle` : The HTML title used in the documentation
* `outputDir` : The output directory absolute path

Just pass them via the DocBox instantiation:

```js
docbox = new DocBox( properties={
    projectTitle = "My Docs",
    outputDir = expandPath( "/mydocs" )  
} );
```

# Generate
Now that you have an instance of DocBox configured with your strategy and its properties, just execute the `generate()` method with its appropriate arguments:

```js
docbox.generate(
    source  = "#expandPath( '/docbox' )",
    mapping = "coldbox",
    excludes = "tests"
);
```