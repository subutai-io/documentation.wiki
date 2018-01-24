# Document Authoring Workflows

There have been several questions about how this all works. Some of the questions raised:

1. Where are all the `dot.md` files? I can only see docx versions.
2. Can I check out the `dot.rst` files and commit them back directly to Github, or should I instead change the files on Google Drive, convert to Markdown and sync from there?
3. And another part I'm still trying to figure out is the Projects dir. Are those links to wikis in GitHub projects? Will then RTD import the contents of the wiki pages, or only link to them on GitHub?

Before answering each one of these questions it might help everyone understand the workflows this project enables and how we can use it to collaboratively author content for our readthedocs site.

The plan is to have maintainers of the RTD site, manage the directory hierarchy and documents through Google Drive and author content through Google Docs for semi-technical project information, and through the GitHub Wiki for technical project specific information.

**NOTE**: The generated Markdown documents are never committed to this repository. They are always downloaded and generated every time. They are marked with a comment embedded with an `ORIGIN` attribute to show they were generated from Google Docs:

```
<!--
ORIGIN: gdocs
-->
```

Removing the Confusion
----------------------

Some confusion starts to occur though, when considering existing Markdown documents authored through the GitHub Wikis. The same confusion occurred with how to handle the restructuredText documents in this project.

### RestructureText Documents

All the restructuredText documents, minus the ones like `index.rst` which are absolutely required will be replaced by Google Docs documents. This way there will be no need to manually maintain any restructuredText documents at all. The present content for some of them can easily be relocated to Google Docs and we can let the script just link them into the TOC in an automated fashion.

### Existing Committed GitHub Wiki Markdown Documents

RestructuredText is rarely used. There's not many and we will easily convert them to be Google Docs documents. The Markdown documents will keep being authored through the GitHub Wiki. They're automatically committed to the Git repository dedicated to the project's wiki. Developers and the community are very used to this mechanism of authoring content. Plus technical GitHub users have a tendency to view project specific technical documentation on the Wiki of the project if not straight in Readme.md files.

The GitHub Wiki is based on the [Gollum](https://github.com/gollum/gollum/wiki) Wiki. It is poorly suited to manage content in a hierarchy. Even if you put Markdown documents into a file hierarchy they are all presented as flat documents in the Wiki. Meaning the Wiki does not present your documents in the file structure used in the Git backing store. You have to use the _Sidebar.md file to create a menu to represent any organization to the documents. We can easily generate this _Sidebar.md file based on the directory hierarchy. However, when creating a new GitHub Wiki document, through the GitHub interface there's really no way to specify where that document will be dropped. It will be put at the root of the git repository used for the wiki. So there's no point to organizing things based on some directory structure.

We chose to use a non-visual embedded element in the Markdown, a comment, to contain a parameter for the parent path of the document. This is not in the directory structure but in terms of the _Sidebar menu structure and the document's position in the RTD TOC tree. 

A GitHub pre/post commit hook, or build task can handle extracting the parent path and enact changes to the RTD TOC tree and rewrite the _Sidebar. Without the parent path parameter, the Markdown file is put into an uncategorized menu parent. If that's not what is optimal or intended, then the job of categorizing it is left up to others managing the documentation. The parameter can be used like so and must be the first comment in the document with the key starting on a new line:

```
<!-- 
PARENT_PATH: /Guide
ORIGIN: github
-->
```

Conclusions
-----------

This approach makes it so we can all author technical and non-technical documents for the overall unified RTD document for the organization using our preferred mechanism through Google Docs and the GitHub Wiki. Checkouts with manual editing of Markdown files are also supported.

<!--
PARENT_PATH: /
ORIGIN: github
-->
