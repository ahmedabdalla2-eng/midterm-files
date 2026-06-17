# Project Documentation: Transfer Equivalency Planner

---

## 1. Project Overview & Architecture

The **Transfer Equivalency Planner** is a clean, self-contained web application designed to help students see how their passed credits transfer to other programs. The application uses a strict, safe matching system: it completely ignores failed or in-progress courses, cleans up text formatting to avoid spelling mismatches, and checks courses against official university catalogs.

### How it is Built
To meet strict project rules, the entire app is built inside a single `HTML5` file (`mt.html`) with no external tools or downloads.

- **Data:** The student's academic history is stored in a simple JavaScript array (`transcriptCourses`). The complete official course lists for the other programs are stored in a structured object (`programs`).
- **Logic:** The app uses standard JavaScript (ES6+) functions like `.filter()` and `.map()` to handle the matching logic automatically when buttons are clicked.
- **Interface:** The layout uses clean, modern CSS with custom styling variables. It updates the page instantly using template literals without needing heavy external frameworks.

---

## 2. Assignment Requirements Checklist (Rubric Mapping)

This application satisfies every rule required by the assignment rubric:

### A. Technology Constraints
- **Single-File Delivery:** Everything (HTML, CSS styling, and JavaScript logic) is combined inside one standalone file (`mt.html`).
- **No External Libraries:** The app does not use external frameworks (like React or Vue) or external styling links (like Tailwind or Bootstrap CDNs). It runs entirely on native browser features.

### B. Automatic Transcript Display
- **Loads on Startup:** The student's transcript table appears automatically as soon as the page finishes loading.
- **All 9 Courses Included:** The table shows the 4 original transcript courses plus the 5 added foundational science and math courses (*Calculus I, Physics I, Basics of Physics I, Intro to Chemistry, Fundamentals of Math*).
- **Two-Column Layout:** The table cleanly splits into two columns: the name of the course and its passed status ("Yes" or "No").

### C. Current Program Display
- The interface clearly shows **Electrical and Electronics Engineering** as the student's current program in a dedicated box at the top.

### D. Target Program Dropdown Options
- The dropdown menu contains exactly three distinct destination options from the school catalog:
  1. *Computer Science*
  2. *Computer Engineering*
  3. *Civil Engineering*

### E. Transfer Button & Equivalency Table
- **Interactive Button:** The final transfer table stays hidden or empty until the user clicks the **Transfer** button.
- **Two-Column Equivalency Table:** Clicking the button creates a new table that matches the student's completed courses against the target program's equivalent options (or shows `N/A`).
- **Filters Out Failed Courses:** The code completely ignores any course marked as `"Passed: No"` using this clean filtering rule:
  ```javascript
  const passed = transcriptCourses.filter(c => c.passed === 'Yes');