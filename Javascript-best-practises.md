# Javascript best practises


	
HTML
DTD – Document Type Definition
The doctype for Which? pages is:
<!DOCTYPE html>
Namespace
The <html> element shall have the following namespace attributes:
lang="en"
Encoding
Must be encoded using UTF-8. For HTML5 this should be:
<meta charset=”utf-8”/>
Semantic
Semantic design must be at the forefront of all HTML development.
Benefits of using good semantics in a document are:
It will be understandable and coherent to people having it read to them with the help of a screen reader or where CSS cannot be applied.
A better search engine ranking, since search engines can more easily distinguish the importance level of the document’s content.
The resulting code will be easier to maintain, promoting separation of content (HTML), presentation (CSS) and behaviour (scripts).
In most cases, there will be less code, which isn’t cluttered by formatting, making the web page faster to load.
Use semantic URLs to assets and re-use existing locations wherever possible.

Checklist
The HTML must validate against the DTD stated above.
Do not use tables for layout.
Use tables for data presented in a tabular format.
Structure the HTML appropriately
Use HTML elements for their intended purpose.
Use semantic class names and id values.
Use HTML efficiently.

CSS
Specification
CSS 2.1 but use CSS3 where well supported and fallbacks are graceful where not. E.g. border-radius is now well supported and in most cases square corners in IE7/8 is acceptable. Also, transparency using rgba is usually okay whilst non-supporting browsers will get an opaque background.
Linking
The <link> method is preferred to @import in the HTML document.
@import can be used in the CSS file to load other CSS files.
If @import is used it should be in this way:
@import ‘/path/to/css/master.css’

and not
@import url(‘/path/to/css/master.css’)

Naming classes and ids
Class and id names must be chosen for their meaning and not for the presentation. E.g. do not use class=”bluetext” or class=”redborder”
The naming convention should be all lowercase with hyphens breaking up the name where appropriate. e.g. id=”search-form” and class=”entry-title”
Avoid creating too many IDs and class names. Consider using the document structure to style content rather than always adding a new class or id. E.g.
Do this
Not this

HTML
HTML

<div id=”utilities”> 
<p>content</p> 
</div>
<div id=”utilities”> 
<p class=”content”>content</p> 
</div>

CSS
CSS

#utilities p { 
..properties… 
}
#utilities .content {…properties…}

To aid streamlining the CSS:
Keep selectors to a minimum.
Use the cascading nature of CSS.
Use class and id in conjunction e.g. <div id=”utilities” class=”menu”>.
Use concatenated class names e.g. <div class=”warning important”>.
Use elements such as <em> and <strong> in their natural state rather than apply styles to a <div> or <span>.
Always use CSS shorthand when there are multiple property declarations.
Colours: when possible use shorthand for hexadecimal values e.g. #36C instead of #3366CC.
Do not wrap URLs with quotes for background images.
Properties
Keep properties to a minimum by using CSS shorthand and do not add unnecessary properties.
Please read this article for advice on writing maintainable code for large sites http://coding.smashingmagazine.com/2012/04/20/decoupling-html-from-css/
Styling hyperlinks
Provide styles for all states and in this order; :link, :visited, :hover, :focus, :active. The last state ‘active’ is helpful for users navigating using a keyboard.
Formatting and organising
Keep the CSS file(s) maintainable and legible. 
The following type of layout is proposed:
/* --------------------------------- 
Which? master styles 
Last updated:  5 Nov 2007 
---------------------------------- */ 
 
body { 
	background: #FFF; color:#333; 
	font: normal 76%/1.4 verdana, helvetica, sans-serif;	 
margin: 0; 
padding: 0; 
} 
 
/* Appropriate Section name */ 
a:visited { 
color: #737373; 
background: #FFF; 
text-decoration: underline; 
} 


Points to note:
File description and last update at head of document.
Organise the CSS into logical sections and use comments to aid understanding.
Property declarations on a new line and indented
Property declarations should be in the order of priority for that element. E.g. a <div> would start with the display, position and box-model properties but a <p> would have font properties first.
The last property should have a closing semi-colon “;”

Hacks
Hacks should be avoided and only used when it is a known and documented bug. On the occasions that they cannot be avoided, a safe workaround must be used. In particular for IE the HTML conditional loading of IE version specific stylesheets should be used.
Third Parties: When a hack is used it is essential that Which? are made aware of this when the code is delivered.
Performance
If the CSS is to be hosted by a third-party then it must be compressed for production use.

JavaScript 
Development guidelines
JavaScript is an enhancement to a web interface providing a behaviour layer and must comply with these guidelines:
Unobtrusive.
Degrade gracefully on non-JavaScript  browsers.
i.e. all pages must still function if JavaScript  is not supported or is disabled by the user.
Be generous with comments. It is useful to leave information that will be read at a later time by people (possibly even yourself) who will need to understand what you have done. The comments should be well-written and clear, just like the code they are annotating.
Variable declarations
Should be declared before they are used.
They should be the first statements in the function body.
If a variable name is unintuitive please add a comment on the same line.
Function declarations
Should be declared before they are used.
Standard formatting
There should be no space between the name of a function and the ( (left parenthesis) of its parameter list.
There should be one space between the ) (right parenthesis) and the { (left curly brace) that begins the statement body.
Example:
function outer() {
//some code
}

Object literal formatting:
There should be no space between the name of a function and the semi-colon.
There should be one space between the semi-colon and “function”
There should then be one space between “function” and the ( (the left parenthesis)
There should be one space between the ) (right parenthesis) and the { (left curly brace) that begins the statement body.
Example (in object literal format):
outer: function () {
//some code
}

Library and framework
Default (and preferred) library: jQuery
As at March 2012 the version in use on which.co.uk is 1.7.1
Quality
Validate with jsLint – see appendix for settings
Use jsDoc for documentation – see appendix for an example
Global variables to be used minimally.
Do not use inline scripting e.g. <a href=”#” onclick=”JavaScript : [….]”>link</a>
Use === and !== instead of == or !=.
Do not use eval
Do not use browser detection. Instead test that the required DOM action is supported e.g. 
if (!document.getElementById || !document.createTextNode) {return;}
More information available from http://javascript.crockford.com/code.html
Function and variable names must follow the camel case convention
Namespaces should be used in-order to provide a unique container to the function (e.g. per supplier) and to help prevent overwriting existing functions.

Performance
Consider using vanilla JavaScript in place of jQuery where supported and appropriate http://addyosmani.com/jqprovenperformance/
Loops
Calculate length outside of the for statement.
Declare the incrementer inside the for statement
Consider using a negative count
Example: var length = object.length;
for (var i = 0; i < length; i += 1) { … }
And 	for (var i = length; i = i--;) { … }

If
Use elseif only once.
Use a switch statement for up to and including 10 cases
Use an array lookup for greater than 10.

jQuery tips
Don't group selectors into one i.e. of $('parent child') use $('parent').find('child').  This is because the selectors work from right to left.
For the 'parent' bit descend from an id whenever possible, then a tag name, then a class and lastly a pseudo or attribute selector (e.g. ":visible"). 
Prefix class selectors with the tag name if possible. 
Use chaining whenever possible. 
Use selector caching whenever possible.

http://addyosmani.com/jqprovenperformance/



http://support.google.com/webmasters/bin/answer.py?hl=en&answer=99170
