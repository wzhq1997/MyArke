(2026-11-29)

### Fixes

- A favorite let go over the tab strip goes back instead of being removed (#548)
- Files dragged from File Explorer onto the edge of a favorite now move into it instead of doing nothing (#556)
- Turning on "Open folders in Arke" no longer briefly writes a registry entry that some antivirus programs flag as an attack (#540)
- Markdown previews no longer show HTML tags as text: images show their description, wrapper tags are hidden, and long text in a centered table column wraps instead of running into the next column (#547)
- Properties starts counting a folder or drive as soon as it has read the item, instead of waiting for the picture and program name, so the size shows up sooner and the window stays responsive
- Properties for a drive now counts the folders the search index skips (build folders) in parallel and shows the totals growing instead of appearing stuck
- Screen readers can use more of Arke: each version on the What's new page says whether it is expanded and its notes can be read, the setup guide takes the focus when it opens (Tab stays in it, Esc closes it and the focus goes back), and the Sort and View options menus open from the keyboard on the checked option, with the arrow keys to move, Enter or Space to pick and Esc to close (#322)
- A submenu in the context menu now closes when the pointer rests on the icon buttons below the rows (#549)