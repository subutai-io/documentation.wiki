The Current Mess
================

It's really important to list where we are, so we can see, where we need to go with our documentation.

How does the community "comfortably" authors docs today?

* **Google Docs** Usually for nontechnical to semi-technical documentation and excellent for collaboration but not so great for organizing it into a table of contents for publication.
* **GitHub Wiki** Mostly technical documentation snippets like a faq, or howto on a specific project technical aspect.

What are the existing silos of docs across the organization?

* **Google Docs**
* **GitHub Wiki**
* **Website HTML**

What are the different kinds of documentation in a project?

* **Non-Technical Product Documentation** (may go semi-technical) Descriptions, ideas, concepts, explanations of the products of the project at the highest level, and an introduction for as wide an audience as possible.
* **Semi-Technical User Materials** Quick start product user guides, how-to guides, and explanations of things like the P2P cloud economy. How to engage and get going.
* **Technical Documentation** Power user HowTos, FAQs, and developer documentation on specific subproject components of products. 

Organization and Structure
==========================

Markdown in the GitHub Wiki, and Google Docs both have weak support for organizing project documentation. Sure in a single document you can organize things but across documents and sections of a website they're not adequate tools. Other tools have emerged like [ReadTheDocs](https://readthedocs.io) to address these problems which generates a searchable website with an organized table of contents and tree. Readthedocs also hosts your project's documentation at docs.<domain> so we would have docs.subutai.io generated and hosted with a proper organization.

ReadTheDocs does not organize your documentation, it is just a tool to help us do that. So we're going to have to figure it out. What's the best structure? If our organization and structure is messy, the tool will produce a mess. Let's get this right by modeling how we want our documentation to be organized hierarchically to facilitate and consider:

* totally new users, and
* how to feed users more knowledge slowly about the products, and 
* what information they need in the natural progression to delve deeper without overwhelming them, and
* separating the concerns of different kinds of people in the audience
  * non-technical viewers and perspective users
  * semi-technical users
  * highly-technical IT and developer types

The best thing to do is just start working on a table of contents and have the community agree on it. [Here's a good starting point.](https://goo.gl/ZwZTRj) When done we can publish and maintain it here in the [index.rst](https://github.com/subutai-io/docs/blob/master/docs/index.rst) or in some intermediate form which is easier to edit and is used to generate the index.rst.

Docs Project Structure
======================

Luckily for us Mike already started. How he found the time is beyond me. Anyways there's a read the docs installation that was created before, I just moved it here and massaged a few things:

* CommonMark Support Added
* Added the GitHub Project Wiki Repositories as Git SubModules
* Added a Vagrantfile to Constantly Autobuild the Readthedocs Website (port 8000 on VM)
* Added some content but that's a work in progress


