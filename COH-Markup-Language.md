CoH markup is similar to HTML and is formatted using angle-bracket enclosed tags.
Tags can have attributes modifying the way they look.
Below is the list of known tags:
note: attributes are given as { ATTRIBUTE_NAME, ATTRIBUTE_DEFAULT_VALUE}

* tag ```<b>```
* tag ```<i>```
* tag ```<color>``` attributes: {"color", "white"}
* tag ```<scale>``` attributes: {"scale", "1.0"}
* tag ```<face>``` attributes:{ "face", "arial" }
* tag ```<font>``` attributes: { "face", ""}, { "scale", "" }, { "color", "" }, { "outline", "" }, { "shadow", "" }
* tag ```<a>``` attributes: { "href", "" }
* tag ```<link>``` attributes: { "color", "green" }
* tag ```<linkbg>``` attributes: { "color", "0" }
* tag ```<linkhover>``` attributes: { "color", "lawngreen" }
* tag ```<linkhoverbg>``` attributes: { "color", "0" }
* tag ```<outline>``` attributes: { "outline", "0" } 
* tag ```<shadow>``` attributes: { "shadow", "0" } 
* tag ```<text>```
* tag ```<ws>```
* tag ```<bsp>```
* tag ```<br>```
* tag ```<table>``` attributes: { "border", "0" } 
* tag ```<tr>``` attributes: { "highlight", "1" }, { "border", "2" }, { "selected", "0" } 
* tag ```<td>``` attributes: { "width", "0" }, { "align", "none" }, { "valign", "none" }, { "highlight", "0" },{ "border", "2" },{ "selected", "0" }
* tag ```<span>``` attributes: { "width", "0" }, { "align", "none" }, { "valign", "none" }, { "highlight", "0" }
* tag ```<p>```
* tag ```<img>``` attributes: { "src", "white.tga" }, { "srchover", "" }, { "align", "none" }, { "width", "-1" },{ "height", "-1" }, { "border", "4" },{ "highlight", "0" }, { "color", "white" }
* tag ```<nolink>```

All ```color``` attribute should take https://www.w3.org/TR/css3-color/#svg-color names as values, or simple hex values encoded as ```#123456```
Supported font ```face``` attributes:
* "redcircle" or "title"
* "verdana-bold" or "heading"
* "verdana" or "body"
* "courier" or "monospace" or "mono"
* "small"
* "computer"
* anything else will set default font (verdana 14pt)
