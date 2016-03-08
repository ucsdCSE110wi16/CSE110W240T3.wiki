- Given I am logged in

  and the categories are loaded

  when I click on a category

  Then the items under that category should be shown

  When I click on an item

  Then the edit dialog pops up

- Given the app is loaded

  When I click the drawer button

  Then the drawer slides open

  When I click on a drawer item

  Then I am taken to it's view

- Given I am logged in

  When I click the add button

  Then a new item popup shows

- Given I am in a category
  
  When I click the new item fab

  Then I am taken to the new item dialog

  Then the category is auto selected
  