Fields are added to a tab using a dynamic filter. The filter is dynamic as it uses the tab ID from when the tab was added. The filter takes the following format:

`
wpfep_fields_$tab_id
`

The `$tab_id` is the ID the tab was given when it was added. The ID of the profile tab is `profile` and therefore if we want to add fields to the Profile tab we would do so like this:

```php
<?php
function wpmark_add_profile_field( $fields ) {
	
	$fields[] = array(
		'id' => 'test_meta', 
		'label' => 'Test Meta',
		'desc' => 'Describe your field here.',
		'type' => 'text', 
		'classes' => 'field-class',
	);
	
	return $fields;
	
}
add_filter( 'wpfep_fields_profile', 'wpmark_add_profile_field', 10 );
?>
```

There area number of args you can use when declaring fields. Lets take a look at each:

1. **id** - this is used for the `name` part of the fields input and should also be the meta key name in which to store the fields value in.
1. **label** - this populates the HTML label of the field
1. **desc** - added below the HTML input to help the user
1. type - this is the type of input to use for this field. You can choose from text, textarea, checkbox, select, email, password or wysiwyg.
1. **classes** - this is any additional CSS classes you would like to add to the input wrapper div

The select box takes some additional args for the different options in the select. You should pass a further args named `options`. Below is an example of how to add a select input:

```php
<?php
function wpmark_add_profile_field( $fields ) {
	
	$fields[] = array(
		'id' => 'test_meta', 
		'label' => 'Test Meta',
		'desc' => 'Describe your field here.',
		'type' => 'select',
		'options' => array(
			array( 'value' => 'value1', 'name' => 'Name 1' ),
			array( 'value' => 'value2', 'name' => 'Name 2' ),
		),
		'classes' => 'field-class',
	);
	
	return $fields;
	
}

add_filter( 'wpfep_fields_profile', 'wpmark_add_profile_field', 20 );
?>
```

## Add Taxonomy/Term in Fields
It allows you to replace options lists with a taxonomy, so instead of doing

```
$fields[] = array(`
  `type => 'select',`
  `options => array(...),`
  `...,`
`);
```

You do this:

```
$fields[] = array(`
  `type => 'select',`
  `taxonomy => 'tags',`
  `...,`
`);
```
1. It allows you to create a set of radio buttons using type => 'radio'
1. It allows you to create a set of checkboxes using type => 'checkbox'. The user can select more than one checkbox.
1. It allows you to create a <select multiple> element using type => 'select multiple'.

_You need to set up the taxonomy/terms separately._