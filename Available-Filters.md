The plugin comes with a number of filters to enable you to alter things without changing the core code. Below is an outline of the filters available for use.

## wpfep_tabs

This is the filter used for adding new tabs to the front end profile. For an example on how to use this filter please see [Adding Your Own Tabs](https://github.com/wpmark/wp-frontend-profile/wiki/Adding-Your-Own-Tabs).

## wpfep_fields_$tab_id

This is the filter to use when you want to add fields to a tab. For example on how to use this filter please see [Adding Fields to a Tab](https://github.com/wpmark/wp-frontend-profile/wiki/Add-Fields-to-a-Tab). This is also a dynamic filter, in that the filter is prepended with the ID of the tab, which is used to identify which tab you want to add your fields to.

## wpfep_reserved_ids

This filter is to allow you to add ids of fields which are reserved and should not be used by others. To be honest it is a development feature and should not really need to be used by anyone.

## wpfep_wysiwyg_textarea_rows

The filter is the number of textarea rows which should be used for `textarea` and `wysiwyg` fields. It is also passed the field ID so that you can apply a filter to a specific field, changing the number of textarea rows for that field only. An example is show below:

```php
<?php
function wpmark_textarea_row( $rows, $field_id ) {
	
	$rows = 10;
	return $rows;
	
}

add_action( 'wpfep_wysiwyg_textarea_rows', 'wpmark_textarea_row', 10, 2 );
?>
```

This example is how to target a specific field id:

```php
<?php
function wpmark_textarea_rows_for_description( $rows, $field_id ) {
	
	/* check this is the description field */
	if( $field_id == 'description' ) {
		
		$rows = 10;
		
	}
	
	return $rows;
	
}

add_action( 'wpfep_wysiwyg_textarea_rows', 'wpmark_textarea_rows_for_description', 10, 2 );
?>
```

## wpfep_wysiwyg_media_buttons

This allows you to add media buttons to a wysiwyg field. By default they are not shown but you could pass `true` to this filter to show them. Again, like the `wpfep_wysiwyg_textarea_rows` filer this filter is passed the field ID so you can target specific fields only.

## wpfep_frontend_styles

This filter allows you to remove the stylesheet added by the plugin so that you can control the styles yourself. An example on how to do this is below:

```php
<?php add_filter( 'wpfep_frontend_styles', '__return_false' ); ?>
```

## wpfep_tabs_js

You can remove the built-in `tab.js` file and then perhaps use your own with this filter. To turn on the tabs javascript file you would use the following:

```php
<?php add_filter( 'wpfep_tabs_js', '__return_false' ); ?>
```

You could then use `wp_enqueue_script` to enqueue your own version.

## wpfep_password_length

By default the plugin requires any passwords to be 12 characters in length. You can alter this by using this filter. An example of how this is done is given below:

```php
<?php
function wpmark_password_length( $length ) {
	
	$length = 20;
	return $length;
	
}

add_filter( 'wpfep_password_length', 'wpmark_password_length', 10 );
?>
```

## wpfep_password_regex

The plugin uses a regular expression to make sure all passwords contain at least 1 uppercase, 1 lowercase character and 1 number. You could use this filter to supply your regular expression to be placed into the `preg_match` function.