# 📌 Concept-1: Understanding Modern Web Architecture (Angular + Rust)

## 🚀 Overview

This concept explores how modern full-stack applications are built using **Angular (frontend)** and **Rust (backend)** along with **PostgreSQL (database)**.

The goal is to understand how data flows across the system — from user interaction to backend processing and database storage — and how type-safe architecture improves reliability and performance.

---

## 🧠 Key Idea

- **Angular** → Handles UI (what users see)
- **Rust** → Handles logic (how system works)
- **PostgreSQL** → Stores data

Together, they form a scalable and high-performance system.

---

## 🧩 Angular Components

Angular applications are built using **components**, which control different parts of the UI.

### Example:

```ts
@Component({
  selector: "app-item-list",
  templateUrl: "./item-list.component.html",
})
export class ItemListComponent {
  items = ["Laptop", "Keyboard", "Mouse"];
}
```
