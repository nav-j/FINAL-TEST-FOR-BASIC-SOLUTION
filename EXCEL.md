#  Step-by-Step Guide: Personal Monthly Expense Tracker

---

##  SECTION A — TABLE SETUP (10 Marks)

###  Step 1: Open Excel

* Open Microsoft Excel → Blank Workbook
* Rename **Sheet1** to `April_Expenses`

  * Right-click the tab → choose **Rename** → type `April_Expenses`

---

###  Step 2: Create the Table

1. In **Row 1**, type these headers:

   | A1   | B1       | C1          | D1         |
   | ---- | -------- | ----------- | ---------- |
   | Date | Category | Description | Amount (₹) |

2. Enter data like this (you’ll add 10 total rows):

| Date      | Category      | Description        | Amount (₹) |
| --------- | ------------- | ------------------ | ---------- |
| 01-Apr-25 | Groceries     | Fruits & Veg       | 500        |
| 02-Apr-25 | Transport     | Bus Pass           | 300        |
| 03-Apr-25 | Entertainment | Movie Tickets      | 400        |
| 04-Apr-25 | Groceries     | Dairy Products     | 250        |
| 05-Apr-25 | Utilities     | Electricity Bill   | 1200       |
| 06-Apr-25 | Rent          | Apartment Rent     | 7000       |
| 07-Apr-25 | Transport     | Cab Ride           | 600        |
| 08-Apr-25 | Groceries     | Household Supplies | 450        |
| 09-Apr-25 | Entertainment | Restaurant Dinner  | 900        |
| 10-Apr-25 | Health        | Medicines          | 750        |

---

###  Step 3: Apply Formatting

1. **Bold Headers:**

   * Select row 1 → press **Ctrl + B**
2. **Add Borders:**

   * Select the full table (A1:D11)
   * Go to **Home → Borders → All Borders**
3. **Add Fill Color to Headers:**

   * Select A1:D1 → **Fill Color (paint bucket icon)** → choose light gray
4. **Format Amount as Currency:**

   * Select D2:D11 → Right-click → **Format Cells → Currency → ₹ (Indian Rupee)**
5. **Data Validation (Category column):**

   * Select B2:B11
   * Go to **Data → Data Validation**
   * Choose **List**
   * In “Source”, type:

     ```
     Groceries,Transport,Entertainment,Utilities,Rent,Health
     ```
   * Click OK 

---

##  SECTION B — SUMMARY TABLE & FORMULAS (20 Marks)

###  Step 4: Create a Summary Table

Below your main table (for example, starting in **F2**):

| F2: Category    | G2: Total Amount |
| --------------- | ---------------- |
| Groceries       |                  |
| Transport       |                  |
| Entertainment   |                  |
| Utilities       |                  |
| Rent            |                  |
| Health          |                  |
| **Grand Total** |                  |

---

###  Step 5: Use `SUMIF` Formula

In **G3** (next to Groceries), enter:

```excel
=SUMIF($B$2:$B$11,F3,$D$2:$D$11)
```

Then drag down the formula to fill all categories.

 Explanation:

* `$B$2:$B$11` → Category column range
* `F3` → Category name in summary table
* `$D$2:$D$11` → Amount column range

---

###  Step 6: Grand Total

In the last cell (**G9**, next to “Grand Total”), type:

```excel
=SUM(G3:G8)
```

 This gives total spending across all categories.

---

##  SECTION C — CHART CREATION (10 Marks)

###  Step 7: Insert a Chart

1. Select the summary table (F2:G8)
2. Go to **Insert → Charts**
3. Choose **Pie Chart** *(or Column Chart)*
4. Add the following:

   * **Chart Title:** “Expense Breakdown – April 2025”
     (Click the title and type)
   * **Data Labels:**

     * Click chart → “+” icon → check “Data Labels”
   * **Light color scheme:**

     * Right-click on slices → **Format Data Series** → choose soft pastel colors

---

##  SECTION D — BONUS FORMATTING & EXTRAS (10 Marks)

###  Step 8: Conditional Formatting

Highlight high expenses:

1. Select Amount column (D2:D11)
2. Go to **Home → Conditional Formatting → Highlight Cell Rules → Greater Than…**
3. Enter `500`
4. Choose **Light Red Fill with Dark Red Text** → OK

---

###  Step 9: Wrap Text

1. Select Description column (C2:C11)
2. Click **Wrap Text** on the Home tab

---

###  Step 10: Adjust Column Widths

* Double-click between column letters (A–D) to **AutoFit**
* Or manually drag to adjust

---

###  Step 11: Save Your File

* Click **File → Save As**
* Choose location → type file name:

  ```
  Excel_Exam_YourName.xlsx
  ```
* Click **Save**

---

##  FINAL CHECKLIST

| Task                   | Completed |
| ---------------------- | --------- |
| 10 Expense Entries     | ☐         |
| Header Formatting      | ☐         |
| Borders & Fill Color   | ☐         |
| Currency Format        | ☐         |
| Data Validation        | ☐         |
| Summary Table          | ☐         |
| SUMIF + SUM Formulas   | ☐         |
| Chart Added            | ☐         |
| Conditional Formatting | ☐         |
| Sheet Renamed & Saved  | ☐         |

*(Tick each box as you complete!)*
