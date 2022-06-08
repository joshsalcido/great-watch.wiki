![image](https://user-images.githubusercontent.com/96600317/172528814-67c6bea0-0403-41af-9c8c-a6b89593c434.png)

[Updated Schema Draft](https://dbdiagram.io/d/629ebfc954ce263527709e59)

Schema proposed associations:

Users hasMany shelves
Users hasMany reviews

Movies hasMany reviews
Movies belongsToMany movieShelves

Reviews belongsTo movies
Reviews belongsTo users

Shelves belongsTo users
Shelves belongsToMany movieShelves
