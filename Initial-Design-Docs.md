# **Biggest tasks need to accomplish**

We aimed at building a book library web service that presents a RESTful API for developers to call using HTTP. The API needs to be able to show features include but not limit to basic operations for users borrowing books in a real-life library. Data will be passed and return by JSON.

# **Technologies we are going to use**

•	Python

•	Flask (simple web framework)

•	PostgreSQL (for data storage)

•	Github (for source control)

•	Swagger (for API documentation)  

•	JSON (for API interoperability)

Both of our team members are new to the above technologies. We have to start getting familiar with them as the project goes on.

# **High-level architecture**

![design](https://user-images.githubusercontent.com/43191898/45894687-fb57c980-bd83-11e8-9d14-2a7158ec8edc.jpg)
 
We will finally develop a client (front end) and the book server (back end). 
The client will call the API through HTTP request and the server will do corresponding response. The database will store information about the books and the states of the books (how many copies left, how many were loaned out to whom, how many days need to return. etc)

# Table (Based on MySQL): 

- **Users**:
userId String, userName String, email String, firstName String, lastName String, phone Integer

- **Books**:
bookId Integer, title String, year Integer, authorId String,  Genre String

- **Copy**:
copyId Integer, bookId Integer, user String, status Integer

- **Order**:
orderId Integer, copyId Integer, copyOwner String, borrower String, orderStatus Integer, create timeStamp, modifired timeStamp, expired timeStamp

- **Author**:
authorId String, name String

- **Notes**:
noteId Integer, copyId Integer, noteContent String

- **PrivateBookList**:
userId String, listId Integer, bookId Integer


# **Basic API functions:**
Get, Post, Put, Delete

- Create Book
- Get Book/Copy
- Delete Book/Copy
- Search Book/Copy by XXXX
- Add/remove/update Note on Book

- Check Availability of Book
- Request Borrowing Book
- Respond to Borrowing request
- Return Book

- Create Private Book List
- Get Private Book List	
- Delete Private Book List		
- Add Book to Private Book List	
- Remove Book from Private Book List	
- Send reminders to borrowers 3 days before return date


