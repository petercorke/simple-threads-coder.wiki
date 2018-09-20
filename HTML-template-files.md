The templating is achieved using [C Template Library 1.0](http://libctemplate.sourceforge.net), by Stephen C. Losen, University of Virginia. 

Full [documentation is here](http://libctemplate.sourceforge.net/doc.html) but only a subset of capability is supported by STL as detailed below.  In particular, CTemplate loops are not supported.

CTemplate does not provide inheritance, but you can use the include capability to bring in common header and footer code. 

You can (and should) use CSS files to make your pages look nice and make it easier to change appearance by editing just the CSS files rather than every web page.

## Value substitution

```html
<p>a = <TMPL_VAR name="a"></p>
<p>b = <TMPL_VAR name="b"></p>
```

Values are strings.  The `webserver.template()` function converts numeric values to strings automatically and with a default format.  A row vector will be converted to a comma separated list.

## If-else

```html
<TMPL_IF name="a">
    <p>a is exists in the structure.</p>
</TMPL_IF>
```
displays the program if the variable `a` in the structure passed to `webserver.template()`, exists and has a non-null value.

```html
<TMPL_IF name="a" value="2">
    <p>a exists in the structure and is equal to 2.</p>
</TMPL_IF>
```
displays the program if the variable `a` in the structure passed to `webserver.template()`, exists and is equal to 2.

An else-if and else clause is also supported

```html
<TMPL_IF name="a">
    <p>a exists in the structure.</p>
<TMPL_ELSE>
    <p>a does not exist in the structure.</p>
</TMPL_IF>
```

```html
<TMPL_IF name="a">
    <p>a exists in the structure</p>
<TMPL_ELSEIF name="b"">
    <p>a does not exist in the structure but b does.</p>
</TMPL_IF>
```

There is no limit on the number of `TMPL_ELSEIF` statements.  The HTML blocks can contain any combinations of HTML and Template tags, ie. you can have substitutions or if-statements.

## Include

```html
<TMPL_INCLUDE name="filename">
```

The tag is replaced with the contents of template file filename and the result is expanded.