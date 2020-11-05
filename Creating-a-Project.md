# Creating a new project
A new project may currently only be created by updating the database manually

`INSERT INTO public.project(published, name) VALUES (?, ?);`

The Name may be whatever you choose. 

The Published parameter can be 0 (not published), 1 (published internally), or 2 (published externally)

The Digital Edition API may be configured to display only Published = 2 or Published = 1 or 2, depending on the requirement.

## Once the project has been created
Once the project has been created, the Digital Edition Tools may be used to further create Collections and Publications

A Collection may Contain one or many Publications e.g. the Collection _Letters to my Mother_ may contain several letters (publications)

### Tools (choose Publisher)
![Publisher Tool](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/tools_menu.JPG)

### Collections
![Collections](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/tool_collections.JPG)

### Publications 
![Publications](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/tool_publications.JPG)