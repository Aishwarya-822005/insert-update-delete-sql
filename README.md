# SQL Practice: Insert, Update, Delete

## Objective:
The goal of this task is to practice how to insert, update and delete data in SQL tables using basic queries.

## Tools Used:
- SQLiteStudio

## What I Did:

1. **Created 4 tables** – Authors, Books, Members, and Borrow.
2. **Inserted sample data** into all tables using `INSERT INTO`.
3. Used `NULL` where some values were missing.
4. **Updated data** like:
   - Changing join date of a member.
   - Adding return date for a borrowed book.
5. **Deleted** some data using `DELETE FROM` with `WHERE` clause to keep it safe.
6. Used **JOINs** to check data between tables using `SELECT` queries.

## Tables Structure:
- Authors: author_id, name  
- Books: book_id, title, genre, author_id  
- Members: member_id, name, join_date  
- Borrow: borrow_id, book_id, member_id, borrow_date, return_date

## Outcome:
Now I have a working database with proper data. All insert, update, delete operations worked well. Also practiced using foreign keys and basic SELECT JOINs.


## Files:
- `insert_update_delete_practice.sql`: SQL file with all the queries used.
- `Source Code`: This file include the screenshot of sourec code and output.
- `README.md`: This file you are reading now.
