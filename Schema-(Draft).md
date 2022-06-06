[Updated Schema Draft](https://dbdiagram.io/d/62969ee454ce263527373199)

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

Genre belongsTo movie

Shelf belongsToMany users\
Shelf hasMany movies

Rating belongsTo movie