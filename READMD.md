This project is a simple Library Management System built using Python. It simulates API behavior without using any web framework.

The system demonstrates how core API concepts work by allowing users to perform operations such as borrowing and returning books using asynchronous programming.



* Understand API design concepts
* Implement CRUD-like operations
* Use asynchronous programming (`async` and `await`)
* Simulate multiple users interacting with the system


* Python
* Asyncio (for asynchronous operations)

---

* Store books using a list of dictionaries
* Borrow books
* Return books
* Simulated API endpoints using functions
* Async execution to handle multiple operations



Each function acts like an API endpoint:

* `borrow_book(book_id)` → borrows a book if available
* `return_book(book_id)` → returns a borrowed book

The system updates the book status dynamically.

---

1. Open terminal or command prompt
2. Navigate to the project folder
3. Run the program:

```bash id="run123"
python main.py
```



* Book 1 borrowed successfully
* Book 2 borrowed successfully
* Book 1 returned successfully


This project supports **Quality Education (SDG 4)** by improving access to library resources and promoting efficient information management.


This project simulates API behavior and does not use frameworks like FastAPI. It is designed for educational purposes.



Sow Abdulrahman
