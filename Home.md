MParser
=======

## Welcome to the MParser!

The MParser is short for Mini (XML) Parser. It is based on one fundamental observation. 
Most IT people don't know nor take advantage of the full XML grammar.
In consequence a significant reduction of XML grammar (from 89 to 25 rules) makes it much more intuitive, 
improves performance and allows to parse most XMLs. For example the MParser works with Jenkins */api/xml files.

## MParser characteristic

The fundamental assumptions for MParser are:
* POJO - use plain Java objects for maximal compatibility.
* Implements own token and grammar engine from scratch, avoided dependencies on any fancy classes.
* High performance and low memory consumption model with event messages similar to SAX.
* Powerful, built-in engine that allows to globally identify and distinguish XML elements while traversing an XML.
* Very simple language to explicitly define structure of XML (their elements like very simple XPath).
* Implements subset of XML grammar that guarantees parsing most of XML files.

All together it gives a parser that:
* Can parse most XML files (as long they uses only the selected rules).
* The jar takes only some KB and doesn't require any external classes.
* Combines advantages of both SAX and DOM: takes minimum resources and allows to unambiguously traverse XML elements.

## Tokens and Grammar

Please continue reading from [Tokens and grammar](https://github.com/AfterWorkTea/mparser/wiki/Tokens-and-grammar)



