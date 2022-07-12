### PlaceholderAPI

For placeholders with an argument, the argument must be included at the end of the placeholder separated by an underscore (_).

| Placeholder                  | Argument     | Description   |
|:-----------------------------|--------------|---------------|
| `%bending_elements%`         |              | Returns all of the player's current elements separated by commas |
| `%bending_element%`          |              | Returns the player's current element (alternatively returns Avatar/NonBender if user has more/less than 1 element |
| `%bending_display_name%`     |              | Returns the player's display name using the proper color to describe their element if not overriden |
| `%bending_selected_ability%` |              | Returns the player's selected ability |
| `%bending_ability_info%`     | `<ability>`  | Returns the description and instructions for the specified ability (`%bending_ability_info_fireblast%`) |