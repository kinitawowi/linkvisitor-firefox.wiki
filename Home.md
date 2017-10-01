Welcome to the linkvisitor-firefox wiki!

The [Link Visitor extension for Firefox](https://addons.mozilla.org/en-US/firefox/addon/link-visitor-3/) provides the ability  to add single or multiple links to the browser history, making them appear visited, without having to actually visit them.  It also allows them to be removed from the history.  

> **Note:**
> For this extension to work, Firefox's privacy settings must be set a minimum of  'Remember my browsing and download history', and the `about:config` option `layout.css.visited_links_enabled` must be set to true.

For a single link, right click on a link and select 'Toggle visited status'.

For selected links, select the area containing the desired links,  right click and select 'Mark Selected Links As' then 'Visited' or 'Unvisited'.

For all links on a page,  right click and select 'Mark Links As' then 'Visited' or 'Unvisited'  (**Note**: this will not appear if you right click on a link or have text selected) Alternatively select the toolbar button and pick the desired option. 

### Preferences:
* **'Always Mark Bookmarks as Visited'**: if set, bookmarked links will not be marked unvisited.
* **'Override Colour of Visited Links'**: if selected, force the style of all visited links to the specified 'Override Colour'
* **'Override Colour'**: The colour to use for overriding the default or site colour on visited links
* **'Override Exceptions'**: A comma delimited list of _hostname_s to exclude from the override behaviour.  
    If the syntax '_hostname_:_colour_' is used, the specified CSS Colour will be used instead of the 'Override Colour'.  If a domain name is used, all sites within the domain will be excluded. (e.g.  example.com will cover www.example.com, forums.example.com, etc.)
* **'Delay Interval'**: This is the delay between marking individual links,  increase this to reduce CPU load, at the cost of time.
* **'Skip history check'**:  Link visitors default behaviour is to check the history for the link,  and only change the link to visited/unvisited if required.  selecting this option will cause link visitor to add or remove the link without checking.    Note: checking the history is quicker than adding a url,  so there is a trade off depending on how many links need to be added vs those that will already be in the history.

Preferences are stored in the browsers local storage unless the browser sync storage is enabled for web extensions.

To enable browser sync storage set webextensions.storage.sync.enabled to true in about:config

> Icon made by [Freepik](http://www.freepik.com) from [www.flaticon.com](http://www.flaticon.com) is licensed under [Creative Commons BY 3.0](http://creativecommons.org/licenses/by/3.0/)

### Known Issues  (v5)
* Configuration of Keyboard shortcuts not currently supported by Firefox 
* The 'v' shortcut key in the context menu to toggle visited status not supported by Firefox