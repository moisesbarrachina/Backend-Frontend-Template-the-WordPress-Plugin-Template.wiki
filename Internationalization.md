    For specify a text that maybe needs translation, WordPress provides the functions: $this->__("string") for direct translation and $this->esc_html_e("string") for translation and scape the HTML characters

    * $this->__("string"): for direct translation
    * $this->esc_html_e("string") for translation and scape the HTML characters
    For more functions search on the WordPress documentation: [link here](https://developer.wordpress.org/plugins/internationalization/how-to-internationalize-your-plugin/)

    With that, a translation plugin will be able to translate your plugin into the visitor language

    But if you want make your own translation for your own plugin: you can allocate the language files on plugin_folder/languages, BFT automatically will set WordPress to search translations on that folder

    The language files are:

    * .pot: Portable Object Template, the master file with all the strings
    * .po: Portable Object, the file with the strings translated to one language
    * .mo: Portable Object, Machine Object, the compiled data of the .po file, WordPress use this file
    
    For create the files you can use programs like [Poedit](https://poedit.net/) or [EazyPo](http://www.eazypo.ca/)