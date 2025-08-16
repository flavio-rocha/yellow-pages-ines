## Overview
Read README.md in the root directory for setup and more details.

## Tasks

### 1. Age calculation bug
**Issue:** The age calculation (getCurrentAge() in Person.ts) ignores the actual birth date (month and day). This results in the age being incremented at the start of each year, even if the person's birthday has not yet occurred. Look into ./data/contacts.json for examples. 

**Task:** Fix the age calculation to consider the full birth date (year, month, and day) so that the age is only incremented after the person's birthday has occurred in the current year.

**Tip1:** Person.getCurrentAge() is the only place where code needs to be changed.

**Tip2:** https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date

---

### 2. Input bug
**Issue:** Input "lo27" or "lo 27" should return "Lorena Berg" contact.

**Task:** Find the bug and fix it.

**Tip:** Debug the code

---

### 3. Small Feature
**Feature:** Add a "Clear Search" button next to the search input. When clicked, it should clear the input field and reset the search results.

**Task:** Implement the feature in the client side.

---

### 4. Large Feature
**Feature:** Add a "Favorite" button next to each contact. When clicked, it should toggle the favorite status of the contact.

**Task1:** Implement the feature in the client side.
**Task2:** Implement the feature in the server side.

## Instructions

- Fork the repository and work on the `ines-challenge` branch.
- Commit each fix/feature separately with clear commit messages.
- Submit your forked repo link when done.

---