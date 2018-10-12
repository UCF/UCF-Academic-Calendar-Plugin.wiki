The UCF-Academic-Calendar-Plugin utilizes a unique layout system that makes it easy to customize how academic calendar events are displayed on your site.

All of the layouts listed below are available with this plugin out-of-the-box.  With a little bit of custom code in your theme's functions.php file (or another plugin), you can change a certain part of how something is displayed, or create a totally custom layout.


## Navigation

- [Included layouts](#included-layouts)
- [Adding or editing an existing layout](#adding-or-editing-an-existing-layout)

-----

## Included layouts

### Classic (Default)
**Layout slug:** `classic`

The classic layout is minimalist and simple; it displays a basic unordered list of event titles, which link out to their corresponding events on the UCF Academic Calendar.

#### Layout hooks
- [[ucf_acad_cal_display_classic_before|Actions and Filters#ucf_acad_cal_display_classic_before]]
- [[ucf_acad_cal_display_classic_title|Actions and Filters#ucf_acad_cal_display_classic_title]]
- [[ucf_acad_cal_display_classic|Actions and Filters#ucf_acad_cal_display_classic]]
- [[ucf_acad_cal_display_classic_after|Actions and Filters#ucf_acad_cal_display_classic_after]]

#### Examples

- Classic layout with default options:

  ![Image of academic calendar events listed in an unordered list](img/classic_default.png)

## Adding or editing an existing layout

When you can't accomplish the customizations you need using CSS overrides, editing any of the [existing layouts listed above](#included-layouts) or creating a new layout is as easy as overriding one or more standard [WordPress filters](https://codex.wordpress.org/Plugin_API#Hooks:_Actions_and_Filters).  **Adding or editing layout hooks will require a developer who can edit your theme or custom plugin.**

Layout hooks in this plugin follow this naming structure:

`ucf_acad_cal_display_SECTION`

where `SECTION` corresponds to the "layout slug" listed under any of the layouts listed above.

Layout hooks are broken out into parts, making it easy to change small chunks of a layout while letting the plugin control the rest.  For instance, to update the title layout in the classic layout, you could override the `ucf_acad_cal_display_classic_title` function.

To view the full list of available layout hooks that can be overridden, check out our [[Actions and Filters docs|Actions and Filters]].

### Adding a new layout

You can create a new layout that utilizes any of the [[layout hooks|Actions and Filters]] provided by this plugin.  By default, all layouts will use the display logic for the classic layout.  Any unique, layout-specific filters you add will be used in favor of the classic layout functions.

Before creating a new layout filter, you should pick a slug for your new layout.  Layout slugs may contain **letters, numbers, and underscores only**.  In the examples below, we'll use the layout slug `mylayout`.

In addition, in order to ensure the layout _name_ is registered for use by a shortcode GUI such as the [WP Shortcode Interface](https://github.com/UCF/WP-Shortcode-Interface), add the layout the layouts list using the `ucf_acad_cal_get_layouts` filter [[described here|Actions and Filters#ucf_acad_cal_get_layouts]].

#### Example

To create the custom layout `mylayout` we'll need to register the layout and create a few templates. For this example, we'll use an `h3` element in the title and a `dl` to display the academic calendar events.

**functions.php**

```php
/**
 * Register the `mylayout` layout
 **/
if ( ! function_exists( 'theme_slug_add_mylayout_layout' ) ) {
    function theme_slug_add_mylayout_layout( $layouts ) {
        if ( ! array_key_exists( 'mylayout' ) ) {
            $layouts['mylayout'] = 'My Layout';
        }

        return $layouts;
    }

    add_filter( 'ucf_acad_cal_get_layouts', 'theme_slug_add_mylayout_layout', 10, 1 );
}

/**
 * Add 'before' portion of mylayout layout.
 **/
if ( ! function_exists( 'theme_slug_mylayout_before' ) ) {
    function theme_slug_mylayout_before( $content, $items, $args ) {
        ob_start();
    ?>
    <div class="ucf-academic-calendar ucf-academic-calendar-mylayout">
    <?php
        return ob_get_clean();
    }

    add_filter( 'ucf_acad_cal_display_mylayout_before', 'theme_slug_mylayout_before', 10, 3 );
}

/**
 * Add title portion of mylayout layout.
 **/
if ( ! function_exists( 'theme_slug_mylayout_title' ) ) {
    function theme_slug_mylayout_title( $content, $items, $args ) {
        ob_start();
        if ( isset( $args['title'] ) ) :
    ?>
    <h3 class="ucf-academic-calendar-title"><?php echo $args['title']; ?></h3>
    <?php
        endif;
        return ob_get_clean();
    }

    add_filter( 'ucf_acad_cal_display_mylayout_title', 'theme_slug_mylayout_title', 10, 3 );
}

/**
 * Add event list portion of mylayout layout.
 **/
if ( ! function_exists( 'theme_slug_mylayout_items' ) ) {
    function theme_slug_mylayout_items( $content, $items, $args ) {
        ob_start();
	?>

	<?php if ( !empty( $items ) ) : ?>
	<dl class="ucf-academic-calendar-list">
        <?php foreach( $items as $item ) : $date = DateTime::createFromFormat( 'Y-m-d H:i:sT', $item->dtstart ); ?>
        <dt class="ucf-academic-calendar-date"><time datetime="<?php echo $date->format( 'Y-m-d' ); ?>"><?php echo $date->format( 'm/d/Y' ); ?></time></dt>
        <dd class="ucf-acadmic-calendar-list-item">
            <a href="<?php echo $item->directUrl; ?>"><?php echo $item->summary; ?></a>
        </dd>
		<?php endforeach; ?>
	</dl>
	<?php else: ?>
	<div class="ucf-academic-calendar-error"><?php echo $fallback_message; ?></div>
	<?php endif; ?>

	<?php
		return ob_get_clean();
    }

    add_filter( 'ucf_acad_cal_display_mylayout', 'theme_slug_mylayout_items', 10, 3 );
}

/**
 * Add 'after' portion of mylayout layout.
 **/
if ( ! function_exists( 'theme_slug_mylayout_after' ) ) {
    function theme_slug_mylayout_after( $content, $items, $args ) {
        ob_start();
    ?>
        </div>
    <?php
        return ob_get_clean();
    }

    add_filter( 'ucf_acad_cal_display_mylayout_after', 'theme_slug_mylayout_after', 10, 3 );
}

```
