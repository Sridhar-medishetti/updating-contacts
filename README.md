Contact Manager

A modern React application designed to manage a dynamic contacts list. This project allows users to seamlessly add new contacts with auto-generated unique IDs, track contact details, and toggle contacts as favorites.

---

## 🚀 Tech Stack

* **Frontend Library:** React.js (Class Components)
* **Styling:** CSS3 (Component-scoped styling)
* **Unique ID Generation:** [uuid v10.0.0](https://www.npmjs.com/package/uuid)
* **Code Quality Tools:** ESLint & Prettier
* **Version Control:** Git & GitHub

---

## ✨ Features

* **Dynamic Contact Creation:** Add new contacts by providing a name and mobile number.
* **Unique Identity:** Utilizes `uuidv4` to ensure every newly created contact has a completely unique ID string.
* **Favorite Toggling:** Easily mark or unmark contacts as favorites with an interactive star/heart status.
* **State Management:** Efficiently manages and updates lists using React's immutable state patterns (`prevState`).
* **Clean UI Layout:** Fully responsive layout built with a dedicated sidebar design system.

---

## 🛠️ Project Structure

```text
on-demand-session-part-2/
├── public/
├── src/
│   ├── components/
│   │   └── ContactItem/
│   │       ├── index.css
│   │       └── index.js         # Individual contact item layout & logic
│   ├── App.css
│   ├── App.js                   # Main application state and entry layout
│   ├── index.css
│   └── index.js                 # React DOM rendering
├── package.json                 # Project dependencies & scripts
└── README.md
