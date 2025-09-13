# 📚 Library Management Analysis Project

## 🔎 Overview
This project focuses on analyzing and managing data for a library system.  
It includes database design, SQL queries, and insights to understand how books, borrowers, and transactions are handled in a library environment.  

The project demonstrates:
- Database creation and schema design  
- Relationships between books, authors, borrowers, and branches  
- SQL queries for data retrieval and reporting  
- Analysis of borrowing trends and inventory  

---

## 🛠️ Tech Stack
- **Database**: MySQL / SQL Server / PostgreSQL (choose the one you used)  
- **Language**: SQL  
- **Tools**: GitHub Desktop, MySQL Workbench / pgAdmin (optional)  

---

## 📂 Project Structure


---

## 🚀 Features & Analysis
- Create and manage library database schema  
- Track books, borrowers, authors, and branches  
- Analyze:
  - How many copies of each book are available per branch  
  - Which borrower has checked out the most books  
  - Borrowing trends by author or branch  

---

## 📊 Example Queries
- **Find how many copies of "The Lost Tribe" are owned by Sharpstown branch:**
```sql
SELECT bc.book_copies_No_Of_Copies
FROM tbl_book b
JOIN tbl_book_copies bc ON b.book_BookID = bc.book_copies_BookID
JOIN tbl_library_branch lb ON bc.book_copies_BranchID = lb.library_branch_BranchID
WHERE b.book_Title = 'The Lost Tribe'
AND lb.library_branch_BranchName = 'Sharpstown';
