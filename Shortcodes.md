This plugin includes the [shortcode](https://codex.wordpress.org/shortcode) noted below, which you can add to your post content to display academic calendar events dynamically.

## Navigation

- [[ucf-academic-calendar]](#ucf-academic-calendar)

-----

## `[ucf-academic-calendar]`

The `[ucf-academic-calendar]` shortcode will display a number of upcoming academic calendar events based on the shortcode's attributes. There are also multiple layouts that can be used to displays the events based on the theme being used. By default, the `classic` layout will be used to display the events and is available no matter which theme you are using.

### Attributes

| Name | Description | Default |
| ---- | ----------- | ------- |
| `calendar_feed` | The feed URL to use to retrieve academic events. | [http://calendar.ucf.edu/feed/upcoming/](http://calendar.ucf.edu/feed/upcoming/)* |
| `calendar_url` | The URL to use with the "View All" button or link in the layout being used. | [http://calendar.ucf.edu/](http://calendar.ucf.edu/)* |
| `count` | 5* |
| `offset` | The number of items to skip before beginning the display loop. An example of how to this can be used is given below | 0* |
| `layout` | The layout to be used in displaying the events. | 'classic'* |
| `is_important` | Determines if all events are pulled from the remote feed, or only those who's `is_important` flag is set to true. | `true` |

_* The default value is determined by the value set in the plugin's option page. The values shown here are the default values for the plugin options. So, for example, if you updated the `limit` option to 3, the default value for the shortcode `limit` attribute would be 3._


### Examples

- Display 6 events with the _classic_ layout.

  ```html
  [ucf-academic-calendar limit="6" layout="classic"]
  ```

- Display 2 lists of events, one showing only a single event with a layout called _featured_ and the other showing the next 5 events using the _modern_ layout.

  ```html
  [ucf-academic-calendar limit="1" layout="featured"]
  [ucf-academic-calendar limit="5" offset="1" layout="classic"]
  ```

- Display events with the default values.
  ```html
  [ucf-academic-calendar]
  ```
