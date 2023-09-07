### Exporting
* Will asynchronously gather all stored data and export them to a compressed json file

### Importing
* Will asynchronously import the specified file and merge all data to the currently used storage engine
* Any online users will have their profiles (bound slots, board, elements and presets) automatically refreshed from the newly imported data

### Migrating from different engines
1. Create an export using `/bending export [file]` and wait for it to complete
1. Stop the server completely
1. Edit bending.conf and change to a different storage engine
1. Start the server again
1. Import the data you previously exported using `/bending import <file>`