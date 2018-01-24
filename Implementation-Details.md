# Implementation Details


Used [word-to-markdown](https://github.com/benbalter/word-to-markdown) originally to convert Word documents in gdocs to Markdown, however we can lose information. Also finding that I can go straight to RestructureText with Pandoc without losing information in the Word Document. This might be the best route for dealing with gdocs. We might want to also abandon using CommonMark support in Sphinx and just translate Markdown into RestructureText letting Sphinx just use that.

Need to handle project wiki markdown differently from exported Google Docs. Need to break conversion apart into two separate steps.

Need to figure out how to generate the TOC and assemble multiple sub-toctree elements so we can build it out properly.

_Sidebar buildout also needs to be handled but separately.

<!--
PARENT_PATH: /
ORIGIN: github
-->