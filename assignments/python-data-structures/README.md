# 📘 Assignment: Python Data Structures

## 🎯 Objective

Practice organizing and working with data by using lists and dictionaries to build a simple book catalog.

## 📝 Tasks

### 🛠️ Create a Book Catalog

#### Description

Represent a small collection of books as a list of dictionaries, with each dictionary storing information about one book.

#### Requirements

Completed program should:

- Create a list named `books` containing at least three books.
- Store each book as a dictionary with `id`, `title`, and `author` keys.
- Give every book a unique integer `id` and string values for its title and author.
- Display each book's title and author.

### 🛠️ Find and Filter Books

#### Description

Write functions that use the list and dictionaries to look up a book by its ID and find all books by a given author.

#### Requirements

Completed program should:

- Define `find_book(books, book_id)` to return the matching book dictionary, or `None` if no book has that ID.
- Define `find_books_by_author(books, author)` to return a list of books by that author.
- Demonstrate both functions with an ID and an author that exist in the catalog.
- Demonstrate the not-found behavior for an ID that is not in the catalog.

### 🛠️ Update the Catalog

#### Description

Extend the catalog program so it can add a new book and update the title of an existing book.

#### Requirements

Completed program should:

- Define `add_book(books, book)` to add a book dictionary to the list.
- Define `update_book_title(books, book_id, new_title)` to update the title of the matching book.
- Keep each book in the same `id`, `title`, and `author` dictionary structure.
- Leave the catalog unchanged when asked to update a book ID that does not exist.
