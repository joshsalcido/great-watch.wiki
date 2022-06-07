[Updated Schema Draft](https://dbdiagram.io/d/629ebfc954ce263527709e59)

Schema proposed associations:

User hasMany shelves\
User hasMany reviews

Movie hasOne genre\
Movie hasOne rating\
Movie hasMany reviews\
Movie belongsToMany shelves

Review belongsToMany movies\
Review belongsToMany users\
Review hasOne rating

Shelf belongsToMany users\
Shelf hasMany movies

Rating belongsTo movie