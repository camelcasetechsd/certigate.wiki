* Design Choices :
 * WYSIWYG editor → FCK editor suggested
 * Menu view inside layout technique → dropdown menu with nested items
 * memory db → memcached suggested


* CRUDs :
 * Tables :
   * Page
     * body → FCK editor
      * menuitem_id [Menu] → unique
      * title
      * created
      * modified
    * Menu
      * title
      * status
      * created
      * modified
    * MenuItem
      * title
      * path → unique
      * page_id
      * menu_id
      * parent_id [Menu] → drop down of titles with tabs corresponding to children level
      * status
      * weight
      * created
      * modified
 * Notes :
    * Delete is not physical, just Deactivate while keeping uniqueness
    * menu order with big menu
    * row color should change for inactive menu or menu item
    * page deactivation is actually menu item deactivation
    * delete icon is hidden if entity is already inactive
    * add custom drop down repo method
    * hide menu from parents when editing itself
    * handle root selection in menu item edit
* View :
  * Layout print menus
    * check how mustache and zend would call action inside layout
    * class per menu item and classes related to weight
  * static part of menus defined in php config file
  * dynamic part of menu items queried from db where status is active,  menu status is active, -and there is a      page corresponding for each menu item for paths array - ordered by order and id ascending
    * save primary menu in fixtures
    * order static and dynamic menus together [root items ordering]
    * all active menus saved in memcache most probably or redis
      * menus → serialized array [check best benchmark in serialization] of multidimensional array as follows :
        * title → [path → 'item_path', children → []] where children can be empty or another array(s) with same structure as just mentioned
      * pages → serialized array of all paths [check best benchmark in serialization]
    * Menu appear in front end only
* Router :
  * viewAction inside PageController will handle all routes that exists in pages array saved in memory
  * query page by menu path
  * use title and body in already made view with div classes to help designers

* Unit Test :
  * PageController :
    * Create/Edit/Delete/List page with menu item
    * Create page then open page -> content appears and menu item appears in page
    * Create page with inactive status ,Open it -> 404 received 
  * MenuController :
    * Create/Edit/Delete/List menu item
    * Create menu -> menu item does not appear, Open it’s path -> 404 received
* Nice To Have :
 * Menu item reorder edit mass action, better if dragging is possible
 * Deactivated items disappear from normal list, while accessible through trash
 * May use DB beside memcache to save queries time
 * Menu item can direct to existing action view instead of static page iff route exists
 * Menu item created through page, instead of two steps creation
 * In case primary menu will be loaded in backend, then db changes in CMS module should flush cached data on the spot

###  35 h elapsed so far