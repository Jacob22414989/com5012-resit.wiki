CLASS Person
   *  name, email
*     get_details()
*     get_permissions()

CLASS Member EXTENDS Person
*     borrowed_books
*     borrow_book(book)      -> mark book Borrowed, add to list
*     return_book(book)      -> mark book Available, remove from list
*     reserve_book(book)     -> mark book Reserved

CLASS Librarian EXTENDS Person
*     add_book(title, author)     -> create and store new Book
*     remove_book(book_id)        -> delete Book from Library
*     generate_overdue_report()   -> list Books past due date

CLASS Administrator EXTENDS Person
*     create_account(person)      -> add new user
*     set_borrow_limit(number)    -> change Member limit

CLASS Book
*     title, author, status, due_date

CLASS Library
*     books, members
*     search(keyword)   -> return matching Books
*     add_book(book)
*     remove_book(id)


MAIN PROGRAM
*     SETUP library, member, librarian, administrator

    REPEAT
*         ASK user to log in as Member / Librarian / Administrator
*         SHOW that role's menu
*         RUN the chosen action (search, borrow, return, reserve,
*             add/remove book, report, manage accounts)
    UNTIL user exits