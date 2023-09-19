    Edit your menu on the variable $this->admin_pages of the file admin/class-your-plugin-admin.php

    Design a BFT menu look like this:
    
```php
        $this->admin_pages = [
            "hello_world" => [
                "page_title" => $this->__("Hello world page"),
                "menu_title" => $this->__("Hello world"),
                "file" => "your-plugin-admin-display-hello-world.php",
            ],
            "blank_page" => [
                "page_title" => $this->__("Blank page"),
                "menu_title" => $this->__("Blank page"),
                "file" => "bft-admin-display-blank-page-with-title.php",
            ],	
        ];	
```

    $this->admin_pages can have all the pages you want, but in BFT the admin pages can't have children, that's only possible on Backend Frontend Template Pro

    Note: the array data is expanded by the function $this->admin_pages_prepare(), if you make an $this->debug_log_write($this->admin_pages) on a page: you can see the actual state of the array on the WordPress Log

    Explaining the WPTT menu:

    1. Automatic parametters added to the array
        * id: the array key
        * More automatic parametters on BFT Pro

    2. Parametters with default data if missing
        * page_title: title of the page, default: $this->admin_pages_page_title_default
        * menu_title: title of the tab of the page, default: $this->admin_pages_page_title_default
        * menu_slug: slug of the page, default: key of the page. The Menu slug will be changed to: $this->admin_pages_slug_name_prefix."_".menu_slug because it's needed a unike page name among the plugins
        * tab_show: if false it doesn't show the tab of the page, even if is the page selected, default: true
        * function: the function for when a page is displayed, default: $this->admin_pages_function_default
        * function_load: loads the function before a page is displayed,default: $this->admin_pages_function_load_default
        * file: the admin/partials file that will be displayed, default: $this->admin_pages_file_default (If the file starts with 'bft-' the file will be loaded of the folder admin/lib/BFT/partials
        * error_throw_what_do, it's used on error_throw, options: show_error: show the error (default option), show_error_and_die: show the error and stop the execution, go_to_parent: go to the parent page and anotes on the GET data the error (only works on BFT Pro and if $triggered_on_function_load = true, because on a normal WordPress function will cause the error: 'Cannot modify header information - headers already sent')
        * error_throw_file_change: change the file option if error_throw_what_do is triggered, default: false
        * capability, default: "manage_options", WordPress capabilities: https://wordpress.org/support/article/roles-and-capabilities/
        * More parametters on BFT Pro
    
    3. Available functions out of the box (you can create whatever function you need)
        * admin_menu_page_display: display the page selected on 'file'
        * More functions on BFT Pro

    4. Functions load available out of the box (you can create whatever function you need)
        * More functions load on BFT Pro
   
    5. Optional parametters
        * page_copy_of: copy the data of a page. Only copy the data not found on the page, neither copy id, is_child, page_parent, menu_slug and children
        * More optional parametters on BFT Pro
    
    6. Your own parametters
        * You can create your own parameter, later on you can access to the info on a function or on a page with: $variable_name = $this->admin_pages_data_get("parametter_name");. And if you want you can retrieve the data of a certain page with $page_name, and retrieve all the array data with $key = false, $variable_name = $this->admin_pages_data_get($key = false, $page_name = NULL)

        * You can set later your own parameter by code with: $this->admin_pages_data_set($key, $data, $page_name = NULL)