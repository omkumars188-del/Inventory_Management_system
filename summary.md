# Project Summary: Inventory Management System

**Language:** Python 3

**Concepts:** Lists, Dictionaries, Functions, Loops, Conditions, Input Validation, Exception Handling, Modules, External Library (`reportlab`), PDF File Output

**Code file:** `inventory.py`

---

## 1. Project Overview

This project is a console-based inventory management system. It keeps a list of items in memory, and each item has an ID, a name, a quantity and a price. A menu lets the user add, view, update, delete and search items, see the total stock value, see a low-stock report, and **save a stock report as a PDF file**. IDs are made automatically (`I101`, `I102`, ...). An item is called low stock when its quantity is below 5. The menu keeps running until the user chooses `0. Exit`.

## 2. What I Have Done

- Stored the items in a list of dictionaries. Each dictionary has the keys `id`, `name`, `quantity` and `price`.
- Made a function `generate_id()` that creates the next unique ID (`I101`, `I102`, ...) using a global counter `next_number`.
- Made a function `find_item()` that uses a **`for` loop** to find an item by its ID, and returns `None` if it is not found.
- Made two functions, `parse_quantity()` and `parse_price()`. They use `try/except` to accept only a non-negative whole number for quantity and a non-negative number for price.
- Made a function `print_table()` that shows items in a neat table using f-string alignment.
- Made a separate function for each menu option: `add_item()`, `view_items()`, `update_item()`, `delete_item()`, `total_stock_value()`, `low_stock_report()`, `search_item()` and `save_stock_pdf()`.
- Checked that the name is not empty when adding an item.
- Showed a low stock alert when an added item has a quantity below `LOW_STOCK_LIMIT` (5).
- In the update option, let the user press Enter to keep the old quantity or price.
- Made the search work on both ID and name. It is not case sensitive and also finds part of a word, using a list comprehension.
- Made a function `calculate_total()` that uses `sum()` with a generator expression to calculate the total stock value (quantity × price for all items). Both `total_stock_value()` and the PDF report use it, so they always show the same number.
- Added **PDF export** (menu option 8) in the function `save_stock_pdf()`, using the `reportlab` library:
  - It imports `reportlab` inside the function with `try/except ImportError`, so the rest of the program still works if the library is not installed.
  - It builds the table data as a list of rows: a header row, one row for each item (ID, name, quantity, price and value = quantity × price), and a final **TOTAL STOCK VALUE** row.
  - It uses `Table` and `TableStyle` to set column widths, colours, borders, striped rows, right-aligned numbers and a bold total row.
  - It uses `Paragraph` for the title, the date and time, and the totals, and `Spacer` for blank space.
  - It collects everything in a list called `story` and creates the file with `SimpleDocTemplate` and `doc.build(story)`.
  - It saves the file with a timestamped name like `stock_report_20261211_163652.pdf`, so an old report is never overwritten.
  - It shows a message and creates no file when the inventory is empty, and handles a save error (`OSError`) without crashing.
- Added the menu line `8. Save stock report to PDF` and a matching `elif choice == "8":` in `main()`.
- Used a **`while True` loop** with `if`, `elif` and `else` for the main menu, and `break` to exit.
- Added a message for wrong menu choices: `Invalid option. Please try again.`
- Used `if __name__ == "__main__":` so the program starts only when the file is run directly.
- Tested the program with the test cases given below.

## 3. Test Cases and Screenshots

### Test Case 1:
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-08-26" src="https://github.com/user-attachments/assets/9d7dfe4b-9d53-45b2-b087-35bb40337cea" />



### Test Case 2:
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-09-38" src="https://github.com/user-attachments/assets/71051bff-e955-46f5-bc7c-765b2f917d47" />



### Test Case 3:
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-11-50" src="https://github.com/user-attachments/assets/c6d75554-65c8-448c-8fd6-74b49e30c62e" />

<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-12-01" src="https://github.com/user-attachments/assets/b8775ed6-b9b7-496a-bc28-b0dfb9c19957" />


### Test Case 4:
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-31-33" src="https://github.com/user-attachments/assets/2c2fea5d-6948-42fa-828e-adcd73e61ba0" />
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-31-53" src="https://github.com/user-attachments/assets/de8c6efb-932c-4ed6-a400-52586eabf39f" />
<img width="1919" height="1149" alt="Screenshot from 2026-11-17 09-32-45" src="https://github.com/user-attachments/assets/5be07c1e-89df-4bbe-ba04-54b68f996bba" />



### Test Case 5: Save stock report to PDF (new feature)

**Input:** Add some items (for example `Pen`, quantity 50, price 10 and `Notebook`, quantity 3, price 40), then choose option `8`.

**Expected output:** The program prints `Stock report saved as 'stock_report_<date>_<time>.pdf'.` The PDF has a table of all items with their values, and the last row shows `TOTAL STOCK VALUE` as `620.00`, which matches option 5.

**Empty inventory:** Choosing option `8` with no items prints `No items in inventory. Nothing to save.` and no PDF is created.

<!-- Add the screenshots of this test case here (terminal output and the opened PDF), in the same way as the test cases above. -->



## 4. Hardships Faced and How I Overcame Them

| Hardship | How I Overcame It |
|---|---|
| **Program crashed on wrong quantity or price.** Typing `abc` gave a `ValueError`. | I made `parse_quantity()` and `parse_price()` with `try/except`. They return `None` for bad input, and the calling function shows an error message. |
| **Negative numbers were accepted.** A quantity or price below 0 made no sense. | I added a check `value >= 0` in both parse functions, so a negative value is treated as invalid. |
| **Decimal quantity was accepted at first.** A quantity like `2.5` does not make sense for items. | I used `int()` for quantity and `float()` for price, so `2.5` is rejected as a quantity but accepted as a price. |
| **Empty item name.** An item with a blank name could be added. | I used `.strip()` and checked `if not name` before anything else, so the item is not added. |
| **IDs repeated after deleting an item.** If IDs were made from the list length, a new item could get the same ID as an older one. | I used a separate counter `next_number` that only goes up, so IDs are never reused. |
| **Changing a global variable.** Python gave an error when I changed `next_number` inside a function. | I declared it with the `global` keyword inside `generate_id()`. |
| **Wrong case in item IDs.** Typing `i101` did not match `I101`. | I used `.strip().upper()` on the ID before searching. |
| **Update changed only half the values.** If the price was wrong, the quantity was already changed. | I check each value before it is saved, and cancel the update with a message when it is invalid. |
| **Keeping the old value when updating.** I wanted the user to change only one field. | I let the user press Enter on a field to keep the old value, by checking `if new_qty:` before updating. |
| **Table columns were not lined up.** Long names and numbers made the output messy. | I used f-string widths like `:<20` and `:>10`, and `:g` for prices, so columns line up and `50.0` prints as `50`. |
| **Search found nothing for small letters.** Searching `laptop` did not find `Laptop`. | I changed both the keyword and the item values to lower case before comparing. |
| **Empty inventory caused confusing output.** View, report and total were shown with no items. | I added a check `if not items` and print `No items in inventory.` instead of an empty table. |
| **Program failed with an `ImportError` about `string`.** I had my own file named `string.py` in the project folder, and Python loaded it instead of its built-in `string` module. | I read the error message, which said to rename the file. I renamed it and deleted the `__pycache__` folder. Now I do not name my files after standard-library modules. |
| **PDF export needs a library that may not be installed.** The program would crash on a computer without `reportlab`. | I imported `reportlab` inside `save_stock_pdf()` with `try/except ImportError`, and the program prints `pip install reportlab` instead of crashing. |
| **Item names with `&` or `<` could break the PDF text.** `Paragraph` reads its text like HTML. | I used `escape()` from `xml.sax.saxutils` on each name before putting it in the PDF. |
| **Long item names ran out of their column.** | I put each name inside a `Paragraph`, so long names wrap onto a second line. |
| **A long report went over more than one page.** The header was only on the first page. | I set `repeatRows=1` in `Table`, so the header repeats on every page. |
| **Total was calculated in two places.** The menu and the PDF could show different numbers if one was changed. | I made one function, `calculate_total()`, and used it in both places. |
| **A new report could overwrite an old one, or fail if the old PDF was open.** | I added the date and time to the file name using `datetime.now()`, so every report has its own file. |
| **Saving could fail** (for example, a read-only folder). | I wrapped `doc.build(story)` in `try/except OSError` and print an error message instead of crashing. |
| **A PDF with no items would be useless.** | I check `if not items` at the start of `save_stock_pdf()` and print a message without creating a file. |

## 5. What I Learned

- How to store records in a list of dictionaries and loop through them.
- How to build a menu-driven program using a `while` loop and functions.
- How to divide a program into small functions that each do one job.
- How to check user input with `try/except` and return `None` for bad values.
- How to use list comprehensions and `sum()` to filter and total data.
- How to format output neatly using f-strings.
- How to use `global` variables, and when they are needed.
- How to test a program against different cases and find the reason for a difference in output.
- How to install and use an external library (`reportlab`) with `pip`, and how to handle the case when it is missing.
- How ReportLab builds a PDF: the data is a list of rows, `Table` and `TableStyle` set the look, a `story` list holds everything in order, and `SimpleDocTemplate` builds the pages.
- How table styles use `(column, row)` positions, and that negative numbers like `-1` count from the end, so `(0, -1)` to `(-1, -1)` is the last row.
- How to make unique file names with `datetime`.
- Why a file must not have the same name as a Python standard-library module.
- Why repeated code (like the total calculation) should be moved into one function.

## 6. How to Run

```bash
pip install reportlab
python inventory.py
```

`reportlab` is needed only for the PDF export (option 8). All other options work without it. PDF reports are saved in the folder where the program is run. Items are kept only in memory, so they are lost when the program stops.

## 7. Files in This Project

```
Inventory-Management-System/
├── inventory.py   # main program
├── images/        # screenshots of the test cases
├── README.md      # project description
└── Summary.md     # this summary
```

PDF reports (`stock_report_*.pdf`) are created in the same folder when option 8 is used.
