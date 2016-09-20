## 1.1.0

Droopy has been rewritten as a mobile-first CSS framework and has had all of its classes renamed to loosely follow Bootstrap conventions. The JavaScript portion of Droopy has remained intact.

**New**

- `<input>` fields are now styled as part of the new `.droopy-form-group` class
- `.droopy-reset-*` classes have been added to reset any offset that may have been set through the `.droopy-offset-*` classes
- `.droopy-col-<breakpoint>` classes have been added with no specified width to allow for these elements to float automatically
- `.droopy-pull-<breakpoint>-<left|right>` classes have been added to float an element a certain direction based on the breakpoint
- New alignment classes have been introduced for elements with `display: block`:
    - `.droopy-margin-<breakpoint>-<left|center|right>`
    - `.droopy-margin-<left|center|right>` are aliases for `.droopy-margin-xs-<left|center|right>`, respectively
- New classes have been added to images to style them as a circle, rounded rectangle, or thumbnail
    - `.droopy-img-<rounded|circle|thumbnail>`
- New `.droopy-img-fluid` class has been added to ensure an image will resize with respect to its parent

**Changes**

- The `.droopy-media-object` and `.droopy-album-text` have been removed from Droopy

**Fixes**

- Both `<button>` and submit buttons have their border removed in to keep a consistent style with the `.droopy-btn` class

## 1.0.1

**New**

- The `tmp()` function was added to Javascript to support quick and easier templates
- Added `.content-photo` to have photos be inline with text

**Fixes**

- The `droopy-row` class will now take up 100% of the width
- The position of the quotes in a blockquote is better placed

**Changes**

- Content inside of a `.droopy-ebt` can be designed to be the default content; it will only be replaced if remote content is not empty

## 1.0.0

- Initial release