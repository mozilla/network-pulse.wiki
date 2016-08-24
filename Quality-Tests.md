Here's a list of things that should work across devices and browsers. 

## Adding a new feature? 

 1. Add tests below. 
 2. Test other items to makes sure nothing got broken

## These things should work

 1. Copy this list into a [new issue](https://github.com/mozilla/network-pulse/issues/new). 
 2. Note your browser and device type. 
 3. Check off items that work. 
 4. Comment on those that don't. 

```
### Splash screen
 - [ ] shows briefly while app loads

### Default view
 - [ ] cards are sorted by most recent at the top
 - [ ] cards display in columns to fit browser width responsively
 - [ ] cards contain title, a paragraph or two of text, two buttons, two icons
 - [ ] `coming soon` height of card fits content 

### Item card
 - [ ] Visit button opens a external link in a new tab
 - [ ] Get Involved button opens a external link in a new tab
 - [ ] link button reveals a URL to share (selected to copy on desktop)
 - [ ] Fav icon shows selected state when tapped

### Item shared. User opens link.
 - [ ] single item detail view displayed
 - [ ] search nav bar is showing with no menu items selected

### Search

#### As soon as the search bar is in focus / user clicks on search bar:
 - [ ] all projects appear
 - [ ] nav bar is hidden
 - [ ] add new project button is hidden
 - [ ] `coming soon` if user was previously on Issues Tab, issues buttons are now hidden
 - [ ] cancel search icon appears

#### When a user begins typing:
 - [ ] hint text is hidden
 - [ ] only applicable cards are visible
 - [ ] shows "not found" messages if there's no matching project
 - [ ] hitting ESC button returns to the tab/page you were on
 
#### `coming soon` URL includes search keyword
 - [ ] URL gets updated with search keyword when search bar loses focus
 - [ ] URL gets updated with search keyword when search bar is in focus and user hits "enter"
 - [ ] Grab the updated URL and visit it on a new tab. Make sure it brings you to the Search view with the keyword prefilled and only matching projects are shown.


#### Clicks on the dismiss button
 - [ ] brings you back to the tab/page you were previously on


### Add Post Icon
 - [ ] Opens form
 - [ ] Add icon turns to Close icon
 - [ ] Form scrolls as expected
 - [ ] post is added to the spreadsheet
 - [ ] card is added to the site

### Featured view
 - [ ] this is default view for a new visitor
 - [ ] only featured cards load
 - [ ] cards are sorted by most recent at the top

### Recent View
 - [ ] all cards load
 - [ ] cards are sorted with most recent at the top

### Favs View
 - [ ] shows message if no items have been faved
 - [ ] shows all faved cards
 - [ ] most recently favourited project should appear first in the list
 - [ ] fav icon shows selected state
 - [ ] clicking on the star again un-favs it (and removes from this screen <--- `coming soon`)

### Issues view
 - [ ] on landing users see message about issues
 - [ ] tapping on an issue only shows cards related to that issue
 - [ ] cards are sorted by most recent at the top
 - [ ] only one tag can be selected at a time
 - [ ] clicking on an selected issue unselects it and brings you to the default Issues Tab view

### 404 screen
 - [ ] shows error message for "project not found" URLs (e.g, https://mozilla.github.io/network-pulse/?id=p1111111111_i_do_not_exist)

```

## Thanks!
