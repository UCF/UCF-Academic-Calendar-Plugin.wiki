## Navigation
- [General ](#general)
- [Display](#display)
- [Feed](#feed)

-----

## General

### Calendar Feed
**Default**: http://calendar.ucf.edu/feed/upcoming/

The URL that academic calendar events will be pulled from. This must have the ending slash.

### Pull Important Events
**Default**: True

When this setting is checked, only events marked `is_important` will be pulled from the academic calendar feed.

### Calendar URL
**Default**: https://calendar.ucf.edu/

When displaying layouts that include a "View All" button or link, this is the URL that will be used.

-----

## Display

### Default Item Count
**Default**: 5

The number of items displayed by default when using the [[\[ucf-academic-calendar\] shortcode|Shortcodes]].

### Default Offset

**Default**: 0

The number of items to skip before displaying the number of items specified in the item count. This can be used to mix up layouts in interesting ways. See the example given [[in the shortcodes section|Shortcodes]] of this wiki.

### Default Layout

**Default**: `classic`

The layout to use when displaying the events. The default layout `classic` is provided in the shortcode. For more information on custom layouts and how to register them, see the [[layouts|Layouts]] page.

-----

## Feed

### Cache Feed Items
**Default**: true

Determines if the academic calendar feed will be cached when items are retrieved. If this is set to `false`, a request will be made to the feed every time a user loads a page with the shortcode on it.

### Cache Expiration (In Hours)

**Default**: 3

The number of hours the academic calendar feed will be cached for.

