1. users
2. projects
3. tags
4. comments
5. likes

#Relation
* user has_many projects
* user has_many likes
* project belongs_to user
* project has_many tags
* project has_many comments
* project has_many likes
* tag has_many projects
* tag has_many users
* comment belongs_to user
* comment belongs_to project
* like belongs_to user
* like belongs_to project