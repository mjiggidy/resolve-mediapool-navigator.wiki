# Welcome to the resolve-mediapool-navigator wiki!

Media Pool Navigator is a Workflow Integration plugin for Davinci Resolve Studio 21.2+.  It provides an alternative way to quickly access Media Pool folders, by typing the Media Pool path directly to a folder, assisted by autocomplete suggestions.

Paths to frequently-accessed folders can be saved as bookmarks for even faster access.

![Embarassing Screenshot](/mjiggidy/resolve-mediapool-navigator/blob/main/docs/main_labeled.png)

## Media Pool Path Input

The Media Pool Path Input is the main text input appearing across the top of the window.  It features inline autocomplete suggestions, as well as a drop down which can be used to select available subfolders for the given path.

At launch, the Media Pool path input is set to the current folder in the active media pool window.

### Opening A Folder In The Media Pool

1. Begin typing a valid folder name
2. Autocomplete will suggest complete names of available folders
3. The combo box drop-down provides a list of all available subfolders, which can also be navigated using the `Up` and `Down` arrow keys
4. With the desired path entered, press the `Enter` key to open that folder in the active Media Pool window

### Using The Path Of A Currently Open Folder

1. Click the (◉) button to set the media pool path input to the path of the current folder open in the active Media Pool window

## Bookmarks List

Favorite paths can be saved as bookmarks, which appear in a list under the media pool path input.  By default, the bookmarks list stays hidden until the first bookmark is added, or by `Alt/Option + Click`ing on the Bookmarks button (★).

![Bookmarks begin hidden](https://github.com/mjiggidy/resolve-mediapool-navigator/blob/main/docs/collapsed.png)

### Adding Bookmarks

1. Enter the path in the media pool path input
2. Click the (★) button to save as a bookmark
   - If the bookmark does not already exist, it will be added to the top of the bookmarks list
   - If the bookmark already exists, it will be selected in the list

### Removing Bookmarks

1. Select the bookmark from the bookmarks list
2. Press the `Delete` or `Backspace` key on your keyboard

### Selecting A Bookmark

* Single-click a bookmark to set the media pool path input to the bookmarked path
* Double-click a bookmark to open the bookmarked location in the currently active Media Pool window

### Rearranging Bookmarks

1. Select a bookmark you wish to move up or down in the bookmarks list
2. Press `Shift + Up Arrow` or `Shift + Down Arrow` on your keyboard to move the bookmark up or down, respectively

### Hiding Or Showing The Bookmarks List

1. Hold `Option` (Mac) or `Alt` (Windows) while clicking the (★) button