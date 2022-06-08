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
