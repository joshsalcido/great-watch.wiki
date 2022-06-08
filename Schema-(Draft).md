![Copy of watch_this_schema](https://user-images.githubusercontent.com/96600317/172528923-7c420932-eb5b-4e71-bd8b-3a86840df2e6.png)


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
