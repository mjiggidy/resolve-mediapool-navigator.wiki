Media Pool Navigator is a Workflow Integration plugin for Davinci Resolve Studio 21.2+.  It provides an alternative way to quickly access a Media Pool folder by typing its full Media Pool path, assisted by autocomplete suggestions.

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

Favorite paths can be saved as bookmarks, which appear in a list under the media pool path input.

### Hiding Or Showing The Bookmarks List

On first run, the bookmarks list stays hidden until you perform one of the following actions:

* [Add a new bookmark](#adding-bookmarks)
* Hold `Option` (Mac) or `Alt` (Windows) while clicking the Save To Bookmarks (★) button, which can be used to toggle visibility at any time

### Adding Bookmarks

1. Enter the path in the media pool path input
2. Click the Save To Bookmarks (★) button to save as a bookmark
   - If the bookmark does not already exist, it will be added to the top of the bookmarks list
   - If the bookmark already exists, it will be selected in the list

### Selecting A Bookmark

* Single-click a bookmark to set the media pool path input to the bookmarked path
* Double-click a bookmark to open the bookmarked location in the currently active Media Pool window

### Finding Bookmarks

1. Click the Find Bookmarks button (🔍) to the left of the list to toggle a text box input, which appears to the right of the button, over the bookmarks list
2. As you type a string into the text box, the bookmarks list will show only paths containing that string
   -  Filtering is case-insensitive

### Rearranging Bookmarks

1. Select a bookmark you wish to move up or down in the bookmarks list
2. Click the Up (⬆) or Down (⬇) buttons to the left of the list to move the bookmark up or down, respectively

### Sorting Bookmarks

* Click the Sort Alphabetically button (𝐀-𝐙) to the left of the list to sort bookmarks alphabetically
* `Alt/Option + Click` the same button (𝐀-𝐙) to reverse the current list order
* Reverse-alphabetical order can be achieved by first sorting alphabetically, then reversing the sort order

### Deleting Bookmarks

1. Select a bookmark you wish to delete from the list
2. Click then Delete Selected Bookmark (✖) button to the left of the list to delete the bookmark

>[!NOTE]
>Functionality for [rearranging](#rearranging-bookmarks), [sorting](#sorting-bookmarks), or [deleting bookmarks](#deleting-bookmarks) is disabled while bookmarks are being filtered by [Find Bookmarks](#finding-bookmarks).