## T1 - Display Books

**Category:** Functional

**Feature:** Display Books

**Test Input:** Menu Option 1

**Expected Result:** All books displayed + "Loaded 11126 books" displayed

**Actual Result:** All books displayed correctly

**Result:** Pass

![T1](https://github.com/user-attachments/assets/25da40d9-f630-428f-b9ec-ba481f2f06f7)

---

## T2 - Search by ISBN

**Category:** Functional

**Feature:** Search by ISBN

**Test Input:** Valid ISBN (0066619912)

**Expected Result:** Correct book displayed

**Actual Result:** Correct book displayed

**Result:** Pass

![T2](https://github.com/user-attachments/assets/d2a608b8-1175-4567-9892-d69603ba00bd)

---

## T3 - Search by ISBN

**Category:** Functional

**Feature:** Search by ISBN

**Test Input:** Invalid ISBN (93999111777)

**Expected Result:** Book not found message displayed

**Actual Result:** Book not found message displayed

**Result:** Pass

![T3](https://github.com/user-attachments/assets/e005533f-b05e-44ef-bcb0-1293c4bc12df)

---

## T4 - Search by Title

**Category:** Functional

**Feature:** Search by Title

**Test Input:** Partial title keyword (Mile)

**Expected Result:** Matching books displayed

**Actual Result:** Matching books displayed

**Result:** Pass

![T4](https://github.com/user-attachments/assets/3ca2a698-ea72-4e75-8036-0678b0315686)

---

## T5 - Borrow Book

**Category:** Functional

**Feature:** Borrow Book

**Test Input:** Available book ISBN

**Expected Result:** Book Borrowed - Due date shown

**Actual Result:** Book borrowed successfully

**Result:** Pass

![T5](https://github.com/user-attachments/assets/a1180517-0668-41db-8e3e-6ab52bc62856)

---

## T6 - Borrow Book

**Category:** Functional

**Feature:** Borrow Book

**Test Input:** Borrowed book ISBN

**Expected Result:** Book not available message displayed

**Actual Result:** Book not available message displayed

**Result:** Pass

![T6](https://github.com/user-attachments/assets/1262af0a-51af-431b-8853-0c6f47ce37f3)

---

## T7 - Return Book

**Category:** Functional

**Feature:** Return Book

**Test Input:** Borrowed book ISBN

**Expected Result:** Book marked available

**Actual Result:** Book returned successfully

**Result:** Pass

![T7](https://github.com/user-attachments/assets/c351ce81-3fcd-44bf-a6f7-9b004221d688)

---

## T8 - Return Book

**Category:** Functional

**Feature:** Return Book

**Test Input:** Available book ISBN

**Expected Result:** Error message displayed

**Actual Result:** Error message displayed

**Result:** Pass

![T8](https://github.com/user-attachments/assets/8e23d888-243e-4741-9bb6-a6d538799a99)

---

## T9 - Reserve Book

**Category:** Functional

**Feature:** Reserve Book

**Test Input:** Borrowed book ISBN

**Expected Result:** User added to waiting list

**Actual Result:** User added successfully

**Result:** Pass

![T9](https://github.com/user-attachments/assets/48505ac8-2835-4107-8e84-871bf468cc1f)

---

## T10 - Reserve Book

**Category:** Functional

**Feature:** Reserve Book

**Test Input:** Available book ISBN

**Expected Result:** Book Borrowed - Due date shown

**Actual Result:** Book marked unavailable

**Result:** Pass

![T10](https://github.com/user-attachments/assets/cd451286-9239-44cf-9b6e-7a6ac0ddbcea)

---

## T11 - View Waiting List

**Category:** Functional

**Feature:** View Waiting List

**Test Input:** Book with reservations

**Expected Result:** Queue displayed

**Actual Result:** Queue displayed correctly

**Result:** Pass

![T11](https://github.com/user-attachments/assets/7cccc269-06a1-40d0-a03b-365effd021e2)

---

## T12 - Queue Processing

**Category:** Functional

**Feature:** Queue Processing

**Test Input:** Return reserved book

**Expected Result:** First user removed from queue

**Actual Result:** Queue updated correctly

**Result:** Pass

![T12](https://github.com/user-attachments/assets/c7508c56-d400-48c9-8a47-06ee5a2ae995)

---

## T13 - Sort Books by Title

**Category:** Functional

**Feature:** Sort Books by Title

**Test Input:** Menu Option 8

**Expected Result:** Books sorted alphabetically

**Actual Result:** Books sorted correctly

**Result:** Pass

![T13](https://github.com/user-attachments/assets/6d2c094e-1855-4f49-884f-033a107aa307)

---

## T14 - Add Book

**Category:** Functional

**Feature:** Add Book

**Test Input:** Valid book details

**Expected Result:** Book added to library

**Actual Result:** Book added successfully

**Result:** Pass

![T14](https://github.com/user-attachments/assets/94a90eb2-3519-443a-9f1e-4ab552351f30)

---