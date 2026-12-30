# Library-Management-System-LMS-

# 📚 BookVerse – Library Management System (LMS)

**BookVerse** is a web-based Library Management System built using Python and Streamlit. It provides an interactive administrative interface for managing a library's book collection, tracking book availability, issuing and returning books, and monitoring transaction history.

## 🚀 Features

### 🔐 Admin Login
- Password-protected admin login interface.
- Session-based login management.
- Administrator credentials are supplied through Streamlit secrets or environment variables.

### 📊 Dashboard
- Displays key library statistics:
  - Total number of books.
  - Available books.
  - Currently issued books.
  - Total transactions.
- Provides a quick overview of the book collection and availability status.

### 📖 Book Catalog
- View all books in the library.
- Search books by title or author.
- Filter books by genre.
- View book details, including author, genre, and availability.

### ➕ Add Books
- Add new books to the collection.
- Specify the book title, author, and genre.
- Prevent duplicate book entries.

### 🗑️ Remove Books
- Remove books from the library collection.
- Prevent removal of books that are currently issued.

### 📤 Issue Books
- Issue available books to individuals.
- Record the name of the person receiving the book.
- Automatically update book availability.

### 📥 Return Books
- Return previously issued books.
- Automatically update the availability status.
- Record return transactions.

### 📘 Issued Books
- View all currently issued books.
- Track the names of individuals to whom books have been issued.

### 📋 Transaction History
- Maintain a session-based record of book-related activities.
- Track book additions, removals, issues, and returns.
- Display the latest transactions first.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Web application framework |
| HTML | Custom interface elements |
| CSS | UI styling and visual enhancements |
| Streamlit Session State | Session-level data management |

## 📂 Project Structure

```text
Library-Management-System-LMS-/
│
├── app.py              # Main Streamlit application
├── requirements.txt    # Project dependencies
└── README.md           # Project documentation
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/anikettiwari670-alt/Library-Management-System-LMS-.git
```

### 2. Navigate to the project directory

```bash
cd Library-Management-System-LMS-
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

The application will open in your default web browser.

## 🔐 Configure Administrator Credentials

Set the following environment variables before starting the application, or add the equivalent keys to `.streamlit/secrets.toml`:

```toml
lms_username = "your_admin_username"
lms_password = "your_strong_password"
```

The application no longer contains a hard-coded default username or password. Keep secrets out of version control.

## ⚠️ Current Limitations

- Book records and transaction history are stored in Streamlit session state rather than a persistent database.
- Application data is not retained across application restarts.
- Authentication reads credentials from Streamlit secrets or environment variables; it is a simple demo login, not a production identity-management system.
- The application currently supports a single administrator interface.
- Book records do not include additional fields such as ISBN, publication year, publisher, or issue dates.

## 🔮 Potential Future Enhancements

- Integrate SQLite, MySQL, or PostgreSQL for persistent data storage.
- Implement secure authentication and password hashing.
- Introduce separate administrator and librarian roles.
- Add book ISBN, publisher, publication year, and category information.
- Track issue dates, due dates, and overdue books.
- Implement automated fine calculation for overdue returns.
- Add book inventory reports and downloadable transaction records.
- Introduce member registration and individual borrowing histories.

## 👨‍💻 Author

**Aniket Tiwari**

GitHub: [@anikettiwari670-alt](https://github.com/anikettiwari670-alt)

---

*BookVerse LMS – Simplifying library operations through an interactive Python-based application.*
