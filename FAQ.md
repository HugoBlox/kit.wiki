Common questions and answers will be listed here.

**I cloned/downloaded Academic but Hugo produces errors when using it with my existing Hugo site**

Academic is a website *framework* rather than just a *theme*. Therefore, you must follow the full installation guide found on the Demo/Documentation website and also in the Github Readme. If you still have problems, first try running Hugo on the Academic Example Site found in the `themes/academic/exampleSite` folder and then compare the configuration parameters in the Example Site's `config.toml` and content files with the files in your existing site.


**Publications and other content are not sorted by newest first**

Hugo/TOML require that the value for the `date` field should be in TOML format, as per the `content/publication/` files in the Example Site. If you want to use a partial date, such as year, you should still complete a full date to make a valid TOML date format - just use `00` or `01` for the unused parts of the date.