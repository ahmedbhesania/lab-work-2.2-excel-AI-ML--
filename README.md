# 📊 Excel Practical – VLOOKUP, HLOOKUP & INDEX-MATCH

## 🚀 Project Overview

This project focuses on powerful **lookup functions in Microsoft Excel** used to search and retrieve data efficiently.
It covers **VLOOKUP**, **HLOOKUP**, and **INDEX-MATCH**, which are essential for data analysis and real-world business applications.

---

## 🎯 Objectives

* Retrieve data using **VLOOKUP (Vertical Lookup)**
* Extract data using **HLOOKUP (Horizontal Lookup)**
* Perform flexible lookups using **INDEX and MATCH**
* Understand differences between lookup methods

---

## 🧠 Topics Covered

---

## 📌 1. VLOOKUP (Vertical Lookup)

### 🔹 Description

VLOOKUP is used to search for a value in the **first column** of a table and return a corresponding value from another column.

### 🔹 Syntax

```id="v1"
=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

### 🔹 Example

```id="v2"
=VLOOKUP(A2, A2:C20, 3, FALSE)
```

### 🔹 Key Points

* Works **vertically (column-wise)**
* Lookup value must be in **first column**
* Use **FALSE for exact match**
* Use **TRUE for approximate match**

---

## 📌 2. HLOOKUP (Horizontal Lookup)

### 🔹 Description

HLOOKUP searches for a value in the **first row** and returns data from a specified row.

### 🔹 Syntax

```id="h1"
=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])
```

### 🔹 Example

```id="h2"
=HLOOKUP("Jan", A1:M2, 2, FALSE)
```

### 🔹 Key Points

* Works **horizontally (row-wise)**
* Lookup value must be in **first row**
* Used when data is arranged horizontally

---

## 📌 3. INDEX and MATCH

### 🔹 Description

A powerful combination used for flexible lookups.

* **MATCH** finds the position
* **INDEX** returns the value

### 🔹 Syntax

```id="i1"
=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))
```

### 🔹 Example

```id="i2"
=INDEX(C2:C20, MATCH(A2, A2:A20, 0))
```

### 🔹 Advantages

* Works in **any direction**
* Not limited to first column
* More flexible than VLOOKUP

---

## ⚖️ Comparison

| Feature         | VLOOKUP           | HLOOKUP        | INDEX-MATCH |
| --------------- | ----------------- | -------------- | ----------- |
| Direction       | Vertical          | Horizontal     | Any         |
| Flexibility     | Low               | Low            | High        |
| Lookup Position | First column only | First row only | Anywhere    |
| Performance     | Medium            | Medium         | High        |

---

## 💡 Applications

* Employee data lookup
* Product price retrieval
* Sales and inventory tracking
* Report automation

---

## 🛠️ Tools Used

* Microsoft Excel
* Lookup Functions
* Data Tables

---

## 📈 Learning Outcome

After completing this project, you will be able to:

* Use VLOOKUP and HLOOKUP efficiently
* Apply INDEX-MATCH for advanced lookups
* Choose the best lookup method based on data structure

---

## 📌 Conclusion

Lookup functions are essential for **data retrieval and automation** in Excel.
While VLOOKUP and HLOOKUP are useful, **INDEX-MATCH provides greater flexibility and efficiency**, making it a preferred choice in advanced data analysis.

---

## 🙌 Author

**Ahmed Bhesania**
Aspiring Data Analyst | AI/ML Enthusiast

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
