### PlaceholderAPI

For placeholders with an argument, the argument must be included at the end of the placeholder separated by an underscore (_).

| Placeholder                  | Argument     | Description   |
|:-----------------------------|--------------|---------------|
| `%bending_elements%`         |              | Returns all of the player's current elements separated by commas |
| `%bending_element%`          |              | Returns the player's current element (alternatively returns Avatar/NonBender if user has more/less than 1 element |
| `%bending_element_color%`    |              | Returns the player's element color as a hex string |
| `%bending_selected_ability%` |              | Returns the player's selected ability |
| `%bending_has_element%`      | `<element>`  | Returns whether the player has the specified element (e.g. `%bending_has_element_earth%`) |
| `%bending_can_bend%`         | `<ability>`  | Returns whether the player can bend the specified ability (e.g. `%bending_can_bend_fireblast%`) |