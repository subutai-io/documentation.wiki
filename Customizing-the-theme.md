Version 0.1

This page describes how we customized the look n' feel of our instance of [Read the Docs](https://readthedocs.org/) to integrate with the other [Subutai](http://subutai.io) websites.

The project uses the bootstrap-based [basicstrap](https://github.com/tell-k/sphinxjp.themes.basicstrap) theme as base. See documentation of basicstrap [here](https://pythonhosted.org/sphinxjp.themes.basicstrap/) . This theme uses [jinja 2](http://jinja.pocoo.org/docs/2.10/) as a template engine.

Theme files are located at `_theme` folder. Inside `_theme` folder, we have the `_static` folder that contains the static files like `css` files, `js` and images. To call a resource from `_theme/_static` you must to use `{{ pathto('_static/pathtoyourfile/file.extension', 1) }}"` (you will need to make explict the number 1 or 0 as a parameter to enable or disable this resource) inside href or src attribute.

To enable your custom css as main css to theme you need to change `theme.conf` and set your css in stylesheet variable.

You can set some layout details inside config.py e.g: 

`html_theme_options = {
  'header_inverse': True,
  'relbar_inverse': True,
}`

The above command changes the header color to the inverse color (Boostrap [navbar-inverse](https://www.w3schools.com/bootstrap/bootstrap_navbar.asp)). See [html_theme_options](http://www.sphinx-doc.org/pt_BR/stable/theming.html) reference.

Project name, Copyright and Author are manipulated by config.py. To use the full width of the page you must use `{{class_row}}` inside the class attribute.

After you make any change, you need to run `make html` or sh `build.sh` to see your new changes.



