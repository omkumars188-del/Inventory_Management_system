# Inventory Management System

**Name:** Om Kumar Singh
**Section:** M
**Roll Number:** RU-26-00585
**Language:** Python 3

## Description

This is a console-based inventory management system written in Python 3. It stores items in memory and lets the user add, view, update, delete and search items. It also shows the total stock value and a low-stock report, and can **save a stock report (item list and total stock value) as a PDF file**. Each item has an automatically generated ID (`I101`, `I102`, ...), a name, a quantity and a price. Items with a quantity below 5 are marked as low stock.

## Features

- Add an item with name, quantity and price (with input validation)
- View all items in a neat table
- Update the quantity or price of an item (press Enter to keep the old value)
- Delete an item by ID
- Search items by ID or name (not case sensitive)
- Total stock value (quantity × price for all items)
- Low-stock report (quantity below 5)
- **Save stock report to PDF** (new): creates a PDF with every item, its value (quantity × price) and the total stock value

## PDF Stock Report

Menu option `8` creates a PDF report of the current inventory. The report contains:

- A title and the date and time it was generated
- A table with the columns **ID, Name, Quantity, Price and Value** for every item
- A final **TOTAL STOCK VALUE** row
- The total number of items and the total stock value at the bottom

How it behaves:

- The file is saved in the folder where the program is run, with a timestamped name such as `stock_report_20261211_163652.pdf`. Each export creates a new file, so older reports are never overwritten.
- If the inventory is empty, no file is created and the program shows a message.
- Long item names wrap onto a second line, and the table header repeats on every page if the report is longer than one page.
- If the PDF cannot be saved (for example, the folder is read-only), an error message is shown and the program keeps running.

## Concepts Used

- Variables and data types
- Conditionals (`if`, `elif`, `else`)
- Loops (`while` and `for`)
- Functions
- Lists and dictionaries
- Error handling (`try/except`, including `ImportError` and `OSError`)
- Importing modules (`datetime`, `xml.sax.saxutils`)
- Using an external library (`reportlab`) to create PDF files
- String formatting with f-strings (for example `{value:,.2f}`)

## Requirements

- Python 3 (a recent version, such as 3.8 or newer, is recommended)
- The **`reportlab`** library, needed only for the PDF export (option 8). All other features work without it.

Install it with:

```bash
pip install reportlab
```

If `pip` shows an `externally-managed-environment` error (common on newer Linux systems), use a virtual environment:

```bash
python -m venv venv
source venv/bin/activate
pip install reportlab
```

## How to Run

1. Make sure Python 3 is installed. Check with:
   ```bash
   python --version
   ```
2. Download or clone this repository.
3. Install the requirement (see above):
   ```bash
   pip install reportlab
   ```
4. Open a terminal in the project folder.
5. Run the program:
   ```bash
   python inventory.py
   ```
6. Choose an option from the menu and follow the prompts. Choose `0` to exit.

The menu looks like this:

```
 Inventory Management System
1. Add item
2. View items
3. Update item
4. Delete item
5. Total stock value
6. Low-stock report
7. Search item
8. Save stock report to PDF
0. Exit
```

## Sample Input and Output

**Adding an item (Test Case 1):**

```
Choose an option: 1
Name: Pen
Quantity: 50
Price: 10
Item added.
ID: I101 | Pen | Qty: 50 | Price: 10
```

**Adding an item with an invalid quantity (Test Case 3):**

```
Choose an option: 1
Name: Pencil
Quantity: -5
Price: 4
Invalid quantity. Quantity must be a non-negative whole number. Item not added.
```

**Viewing items:**

```
------------------------------------------------------
ID      Name                     Quantity         Price
------------------------------------------------------
I101    Pen                            50            10
I102    Notebook                        3            40
------------------------------------------------------
```

**Total stock value (Test Case 4):**

```
Choose an option: 5
Total stock value: 620
```

**Saving the stock report as a PDF:**

```
Choose an option: 8
Stock report saved as 'stock_report_20261211_163652.pdf'.
```

The PDF for the two items above contains:

```
                Inventory Stock Report
        Generated on 11 December 2026, 04:36 PM

ID      Name        Quantity      Price       Value
I101    Pen               50      10.00      500.00
I102    Notebook           3      40.00      120.00
        TOTAL STOCK VALUE                    620.00

Total items: 2
Total stock value: 620.00
```

**Saving a report with no items:**

```
Choose an option: 8
No items in inventory. Nothing to save.
```

Screenshots of all test cases are in the `images/` folder and in `Summary.md`.

## Project Structure

```
Inventory-Management-System/
├── inventory.py   # main program
├── images/        # screenshots of the test cases
├── README.md      # project description
└── Summary.md     # project summary, difficulties and solutions
```

PDF reports (`stock_report_*.pdf`) are created in the same folder as the program when option 8 is used.

## Notes

- Items are stored only in memory, so all data is lost when the program stops. A PDF report is a snapshot of the stock at the moment it was saved.
- If `reportlab` is not installed, option 8 shows an install message and the rest of the program still works.
- Do not name any file in the project folder after a Python standard-library module (for example `string.py`, `random.py` or `datetime.py`). Python would load your file instead of the built-in module and the program would fail with an import error.
