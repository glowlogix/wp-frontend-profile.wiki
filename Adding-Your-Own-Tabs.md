The plugin is built with extensibility at its core and therefore it allows you to alter many aspects of the plugin. One these flexible options is that you can add your own tabs along with the default Profile and Password tabs. To do this you will need to use the `wpfep_tabs` filter. An example of how to add a new tab is given below:

```php
<?php
function wpmark_add_tab( $tabs ) {

    /* add our tab to the tabs array */
    $tabs[] = array(
        'id' => 'wpmark_tab',
        'label' => 'Testing',
        'tab_class' => 'testing-tab',
        'content_class' => 'testing-content',
    );

    /* return all the tabs */
    return $tabs;

}

add_filter( 'wpfep_tabs', 'wpmark_add_tab', 30 );
?>
```

This will add a new tab with the ID `wpmark_tab` and the label `Testing`. The ID is important and is needed for adding fields to your tab. You can add a custom class to the tabs `<li>` tag using the `tab_class` arg. Here we are given the `<li>` tag an additional class of `testing-tab`. Similar the tabs content wrapper can have a custom class added too, using the `content_class` arg.