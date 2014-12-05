The plugin comes with a number of action hooks to allow developer to hook into the plugin code at various parts. Below is an outline of the available hooks.

`wpfep_before_tab_fields`

The hooks is fired before a tabs fields are outputted. Therefore if you want to add something to the top of a tab this is the hook to use. It is passed the following args:

* **$tab** - this is the full array of tab args passed when the [tab was created](https://github.com/wpmark/wp-frontend-profile/wiki/Adding-Your-Own-Tabs)
* **$user_id** - this is the current logged in users id

Below is an example of how to add content before a tabs field are outputted:

```php
<?php
function wpmark_before_profile_tab_fields( $tab, $user_id ) {
	
	/* only do this for the profile tab */
	if( $tab[ 'id' ] != 'profile' )
		return;
	
	echo '<p>Content before the profile tab fields!</p>';
	
}

add_action( 'wpfep_before_tab_fields', 'wpmark_before_profile_tab_fields', 10, 2 );
?>
```

`wpfep_after_tab_fields`

This works in the same way as `wpfep_before_tab_fields` but is fired after all the tabs fields are outputted. It is also passed the same args.

`wpfep_before_tabs`

The hook is fired before the tabs themselves are started, prior to the tabs `<ul>` tag is started. Therefore this is the hook to use if you want to output content above the tab 'tabs' themselves. The hook is passed two args:

* **$tabs** - is an array of all the tabs added
* **$user_id** - is the current logged in users id

Below is an example of how to add a title before the tabs are outputted:

```php
<?php
function wpmark_before_tabs( $tabs, $user_id ) {
	
	echo '<h2>A Title</h2>';
	
}

add_action( 'wpfep_before_tabs', 'wpmark_before_tabs', 10, 2 );
?>
```