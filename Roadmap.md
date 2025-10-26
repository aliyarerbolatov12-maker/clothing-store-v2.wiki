# 🧭 E-Commerce Roadmap

> This roadmap outlines the major upcoming milestones and architectural improvements planned for the E-Commerce Monorepo.

---

## 🚀 Phase 1 — Architecture Refactor (in progress)

### 🎯 Goals
- Migrate to **Feature-Sliced Design (FSD)**
- Restructure folders and modules for scalability
- Refactor shared utilities and components

### ✅ Tasks
- [x] Analyze current project structure  
- [ ] Create new FSD folders (`entities`, `features`, `widgets`, `pages`, `shared`)  
- [ ] Move existing code gradually  
---

## 🧱 Phase 2 — Backend Expansion

### 🎯 Goals
- Improve backend API structure and stability
- Add full CRUD endpoints for products, users, and orders
- Introduce **Admin Panel API** and **role-based access**

### ✅ Tasks
- [ ] Implement product CRUD  
- [ ] Add authentication & JWT refresh tokens  
- [ ] Create `/admin` protected routes  
- [ ] Connect database migrations (Prisma)  
- [ ] Add caching / performance improvements  

---

## 🛍️ Phase 3 — E-Commerce Features

### 🎯 Goals
- Expand core user features (cart, filters, profile)
- Optimize rendering and API calls
- Add checkout flow and payment system

### ✅ Tasks
- [ ] Add dynamic **Cart** with state management  
- [ ] Add **User Profile** with order history  
- [ ] Improve filters & sorting logic  
- [ ] Integrate **Payment Gateway (Stripe / PayPal)**  
- [ ] Add product reviews  

---

## 🧑‍💻 Phase 4 — Admin Panel

### 🎯 Goals
- Build a modern, protected admin dashboard
- Manage products, users, and analytics

### ✅ Tasks
- [ ] Create admin UI pages  
- [ ] Add table views with pagination and search  
- [ ] Add product editing & upload management  
- [ ] Add simple analytics dashboard  

---

## ⚙️ Phase 5 — Optimization & Documentation

### 🎯 Goals
- Optimize builds, bundle size, and API performance
- Add full internal documentation

### ✅ Tasks
- [ ] Setup ESLint + Prettier rules  
- [ ] Write developer guides in `/docs`  
- [ ] Add type safety and API validation  
- [ ] Deploy and connect CI/CD (GitHub Actions, Vercel, etc.)

---

## 🎨 Figma Designs

You can find all current layouts and design prototypes here:  
👉 [Figma — E-Commerce Monorepo Design](https://www.figma.com/file/https://www.figma.com/design/LuB2pSpubX86beqMOLgkC6/E-commerce-Website-Template--Freebie---Community-?node-id=0-1&t=n6y0m4Ss6NtloBOb-1)

---

## 🗓️ Release Goals

| Milestone | Description | Target |
|------------|--------------|---------|
| **v1.0.0** | Core frontend + backend + cart | ✅ Released |
| **v2.0.0** | FSD refactor + admin panel + add Frontend features | 🚧 In Progress |
| **v3.0.0** | Payment integration + full docs | 🔜 Planned |

---

