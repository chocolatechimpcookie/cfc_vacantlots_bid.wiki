## Search for tools
Ideally we would be able to autogenerate documentation from documentation in the code itself. Then it would be great if we can upload this documentation to a site like https://readthedocs.org/.

Jsdoc looks good http://usejsdoc.org/. It compares well against other auto-documentation generators according to this [article](http://blog.fusioncharts.com/2013/12/jsdoc-vs-yuidoc-vs-doxx-vs-docco-choosing-a-javascript-documentation-generator/). And I found a [template](https://www.npmjs.com/package/jsdoc-sphinx) for converting the output of Jsdoc to [reStructuredText](http://docutils.sourceforge.net/rst.html) which can be used by [sphinx](http://www.sphinx-doc.org/en/stable/index.html), which is a tool that can convert documentation into a format that Read-the-docs can understand.

The only problem is that when I tried Jsdoc on our server.js file, it could not handle the arrow functions ( => ). If we can find a way around that then it is a great option.


