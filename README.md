# 📝 Task App – Stylish To-Do Manager  
A simple, clean, and stylish **Task Management Web App** built using **HTML, CSS, and JavaScript**.

This app allows you to:  
✔ Add new tasks  
✔ View task details  
✔ Delete tasks with swipe gesture  
✔ Beautiful animated UI  
✔ Fully responsive for mobile users  

---

## 🚀 Features

### ✔ Add Tasks  
Users can add tasks with a title and detailed description.

### ✔ Swipe to Delete  
Tasks can be deleted by swiping left, just like real apps.

### ✔ Detail View  
Click any task to view the full description on a separate page.

### ✔ Smooth Animations  
Modern UI with gradients, shadows, transitions, and mobile-friendly layout.

### ✔ Responsive Design  
Automatically adjusts for all screen sizes (desktop, tablet, mobile).

---

## 📂 Project Structure

📁 Task-App
│── index.html # Main application file
│── README.md # Project documentation


This project uses **no external libraries** — pure HTML, CSS, and JavaScript.
## 💡 How It Works

### 1. Tasks are stored in a JavaScript array
```js
let tasks = [
    {id:1,title:"Buy Groceries",desc:"Milk, eggs, bread"},
    {id:2,title:"Study JavaScript",desc:"Revise ES6, DOM"},
];
2. Dynamic Task Rendering
loadList() automatically creates UI cards using JavaScript.

3. Swipe to Delete
Swipe left to reveal delete button using pointer events.

4. Add New Task
User enters title & description → task instantly appears in the list.