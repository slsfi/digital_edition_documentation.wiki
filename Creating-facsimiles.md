# How to connect facsimiles to a publication
## 1. Select project

![select a project](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/tei_menu.png)

## 2. Select ”Publisher”

## 3. Select a Collection (double-click)

![select collection](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/publisher_menu.png)

## 4. Select a Publication
 
![select publication](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/select_publication.png)

## 5. Create a new Facsimile Collection

![create facsimile collection](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/create_facsimile_collection.png)

## 6. Select the new Collection in the list and connect it to the publication

![Connect facsimile collection](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/connect_facsimile_collection.png)

## 7. Once connected, create a folder on your computer named after the Collection ID (e.g. 2039)

![list connections](https://github.com/slsfi/digital_edition_documentation/blob/main/assets/list_connected_facsimiles.png)

## 8. The Folder should contain four (4) folders 1, 2, 3, and 4
* -2039
* * -1
* * -2
* * -3
* * -4

Each of the subfolders should contain the facsimiles (image files) (folder 1 with the highest resolution, 4 with lowest). **The files must be named from 1.jpg, 2.jpg -> [number].jpg.**

## 9. Upload the folder to the server defined in the API docker-compose.yml
- /var/www/facsimiles/:/var/topelius/facsimiles/

