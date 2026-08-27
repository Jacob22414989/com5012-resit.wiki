# Functional Requirements
* Authentication – The system shall allow Members, Librarians, and Administrators to log in with role-based access to their respective functions.
* Search – The system shall let a Member search for books by title or author and view their current availability status.
* Borrowing – The system shall allow a Member to borrow an available book, updating its status to "Borrowed" and setting a due date.
* Borrow limit enforcement – The system shall prevent a Member from borrowing more than 5 books at once.
* Returning – The system shall allow a Member to return a borrowed book, updating its status back to "Available".
* Reservation – The system shall allow a Member to reserve a book that is currently on loan, and automatically expire the reservation after 3 days if uncollected.
* Book record management – The system shall allow a Librarian to add, update, or remove book records.
* Reporting – The system shall allow a Librarian to generate a report listing all overdue books.
* Account management – The system shall allow an Administrator to create and manage Member and Librarian accounts.
* Rule configuration – The system shall allow an Administrator to set library rules such as the borrowing limit and late-return penalties.


# Non-Functional Requirements
* Performance – Borrowing, returning, and reservation actions shall be processed within 2 seconds under normal load.
* Usability – The menu-driven interface shall let a new user complete a borrow or return action without prior training.
* Reliability – The system shall handle invalid input (e.g. an unavailable book, an unknown book ID) gracefully, without crashing.
* Data consistency – Book status changes shall always be reflected immediately and consistently across all views (search results, reports, member records).
* Security – Role-based permissions shall ensure a Member cannot access Librarian- or Administrator-only functions.
* Maintainability – The codebase shall use OO principles (inheritance, encapsulation, polymorphism) so new roles or book types can be added with minimal changes to existing classes.
* Scalability – The design shall support a growing catalogue and member base without requiring structural changes to the core classes.
* Portability – The system shall run on any platform with a standard Python 3 interpreter, without external dependencies.
