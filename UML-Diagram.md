## Part 4
The UML was developed using [draw.io](http://draw.io)
![UML Part 3](https://github.com/CMPUT301F20T14/BookBox/blob/master/doc/uml_part_4.png)


## Part 3
The UML was developed using [draw.io](http://draw.io)
![UML Part 3](https://github.com/CMPUT301F20T14/BookBox/blob/master/doc/uml_part_3.png)


## Part 2
UMLetino was used for designing the UML diagrams. You can access UMLetino [here](http://www.umlet.com/umletino/umletino.html) to open the .uxf files.

![uml_part_2](https://github.com/CMPUT301F20T14/BookBox/blob/master/Part%202%20Checkpoint/UML%20Diagram/uml_part_2.png)

The important model classes are User, Book and Request.

* User knows the app user's contact information.
* User knows the app user's owned books.
* User knows the app user's borrowed books.
* User knows how to add image to profile.
* User knows how to delete books.
* User knows how to add books.

***

* Book knows its author, ISBN, owner and title.
* Book knows its status.
* Book knows the person it is lent to (if any).
* Book knows how to add a photo.

***

* Request represents a request for a book.
* Request knows who made the request.
* Request knows to whom the request was made.
* Request knows whether it is accepted.
* Request knows a location specified by owner in case request is accepted.