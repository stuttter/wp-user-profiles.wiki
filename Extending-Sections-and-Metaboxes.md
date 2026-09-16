# Extending Sections and Metaboxes

## Add a metabox to an existing section

Each registered section exposes an action named `wp_user_profiles_add_{$section_id}_meta_boxes`.

```php
add_action( 'wp_user_profiles_add_profile_meta_boxes', function ( $screen, $args ) {
	add_meta_box(
		'my-profile-data',
		__( 'Project Details', 'my-plugin' ),
		'my_profile_data_metabox',
		$screen,
		'normal',
		'default',
		$args
	);
}, 10, 2 );
```

Use the matching save filter, such as `wp_user_profiles_save_profile_section`, to validate authorization, verify nonces, sanitize input, and update data.

## Add a section

`wp_user_profiles_sections` filters the section registry. A section needs stable `id`, `slug`, `name`, `cap`, `icon`, and `order` values. Complex sections should extend `WP_User_Profile_Section`, register themselves during `init`, and implement metabox, save, and help behavior.

## Compatibility section

If an extension only uses WordPress's legacy profile actions, allow it to appear in Other rather than duplicating its UI. The `wp_user_profiles_show_other_section` filter controls whether that section is registered.

## Stable identifiers

Section IDs, slugs, metabox IDs, and form field names are public integration points. Changing them can break saved metabox state, URLs, hooks, and third-party save handlers.
