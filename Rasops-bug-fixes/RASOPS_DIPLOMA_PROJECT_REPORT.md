# RASOPS
## Restaurant / Hotel Order Management System

### A Diploma Project Report

---

**Submitted in partial fulfilment of the requirements for the award of**

**Diploma in [Your Branch Name]**

---

| | |
|---|---|
| **Submitted By** | [Your Full Name] |
| **Enrollment No.** | [Your Roll Number] |
| **Department** | [Computer Science / IT / etc.] |
| **Institute** | [Your College Name] |
| **Academic Year** | 2025–2026 |
| **Guide Name** | [Guide Name] |
| **Project Title** | Rasops – Multi-Hotel Restaurant Order Management System |

---

<div style="page-break-after: always;"></motion>

## CERTIFICATE

This is to certify that the project report entitled **“Rasops – Restaurant / Hotel Order Management System”** submitted by **[Student Name]** bearing enrollment number **[Roll No.]** is a bonafide record of work carried out by him/her under my supervision and guidance.

The matter embodied in this report has not been submitted earlier for the award of any degree or diploma.

<br><br>

**Guide**  
Name: _______________________  
Designation: __________________  
Signature: ___________________  
Date: _______________________

<br>

**Head of Department**  
Name: _______________________  
Signature: ___________________  
Date: _______________________

<div style="page-break-after: always;"></div>

## ACKNOWLEDGEMENT

I would like to express my sincere gratitude to everyone who supported me during the development of the **Rasops** project.

I am deeply thankful to my project guide **[Guide Name]** for valuable suggestions, regular reviews, and encouragement throughout the development lifecycle.

I thank the **Head of Department** and all faculty members of **[Department Name]** for providing laboratory facilities and academic guidance.

I am grateful to my family and friends for their continuous motivation.

Finally, I acknowledge the open-source community behind **React**, **Node.js**, **Express**, **MySQL**, and **Razorpay**, whose tools made this project possible.

<br>

**[Your Name]**

<div style="page-break-after: always;"></motion>

## TABLE OF CONTENTS

1. [Abstract](#1-abstract)  
2. [Introduction](#2-introduction)  
3. [Problem Statement](#3-problem-statement)  
4. [Objectives](#4-objectives)  
5. [Scope of Project](#5-scope-of-project)  
6. [Existing System vs Proposed System](#6-existing-system-vs-proposed-system)  
7. [Software & Hardware Requirements](#7-software--hardware-requirements)  
8. [Technology Stack](#8-technology-stack)  
9. [Full Architecture Diagram](#9-full-architecture-diagram)  
10. [Complete Working Flow](#10-complete-working-flow)  
11. [Frontend Explanation (Screen-by-Screen)](#11-frontend-explanation-screen-by-screen)  
12. [Backend Explanation](#12-backend-explanation)  
13. [Database Explanation with Tables](#13-database-explanation-with-tables)  
14. [API Flow Explanation](#14-api-flow-explanation)  
15. [Authentication & Login Flow](#15-authentication--login-flow)  
16. [Full Module Explanation](#16-full-module-explanation)  
17. [Every Button Explanation](#17-every-button-explanation)  
18. [Hotels Module – Deep Explanation](#18-hotels-module--deep-explanation)  
19. [Invites Module – Deep Explanation](#19-invites-module--deep-explanation)  
20. [Managers Module – Deep Explanation](#20-managers-module--deep-explanation)  
21. [Settings Module – Deep Explanation](#21-settings-module--deep-explanation)  
22. [Dashboard Module – Deep Explanation](#22-dashboard-module--deep-explanation)  
23. [Menu Module – Deep Explanation](#23-menu-module--deep-explanation)  
24. [Tables & QR Module – Deep Explanation](#24-tables--qr-module--deep-explanation)  
25. [Orders Module – Deep Explanation](#25-orders-module--deep-explanation)  
26. [Payment Flow (Razorpay)](#26-payment-flow-razorpay)  
27. [Notifications System](#27-notifications-system)  
28. [File Structure Explanation](#28-file-structure-explanation)  
29. [Folder-by-Folder Code Explanation](#29-folder-by-folder-code-explanation)  
30. [Important Code Snippets with Meaning](#30-important-code-snippets-with-meaning)  
31. [Testing & Results](#31-testing--results)  
32. [Problems Faced and Fixes](#32-problems-faced-and-fixes)  
33. [Advantages](#33-advantages)  
34. [Limitations](#34-limitations)  
35. [Future Scope](#35-future-scope)  
36. [Viva Questions & Answers](#36-viva-questions--answers)  
37. [Conclusion](#37-conclusion)  

---

## 1. ABSTRACT

**Rasops** is a web-based **restaurant and hotel order management system** designed to digitize dine-in operations. The system supports **two primary user roles—Owner and Manager—and a public Customer interface** that does not require login.

Owners can register multiple hotels (up to ten per account), invite managers via email, assign managers to hotels, and manage subscriptions. Managers operate day-to-day functions: menu management, table management with **QR-code-based ordering**, live order tracking, payment confirmation, and analytics dashboards. Customers scan a table QR code, register basic details, browse the menu, place orders, pay online or request manual payment approval, and submit feedback.

The application follows a **three-tier architecture**: React frontend (presentation), Node.js/Express backend (business logic and REST APIs), and MySQL database (persistent storage). **JWT** secures authenticated routes; **Razorpay** handles subscriptions and customer payments; **Web Push** and service workers support real-time notifications.

Development-mode enhancements allow local testing without email verification. The project demonstrates practical skills in full-stack development, role-based access control, payment gateway integration, and real-world workflow automation suitable for diploma-level evaluation.

**Keywords:** Restaurant Management, QR Ordering, React, Node.js, Express, MySQL, JWT, Razorpay, Role-Based Access Control.

---

## 2. INTRODUCTION

The hospitality industry increasingly depends on digital tools to reduce manual errors, speed up service, and improve customer experience. Traditional paper menus and verbal order-taking are slow, error-prone, and difficult to track.

**Rasops** (Restaurant Operations System) addresses these challenges by providing a unified platform where:

- Hotel owners manage multiple properties from one account.
- Managers run operations for a selected hotel.
- Customers order food directly from their smartphones using QR codes placed on tables.

The project is implemented as a **Single Page Application (SPA)** using React on the client and a RESTful API server using Node.js and Express. Data is stored in a relational MySQL database accessed through Sequelize ORM.

This report documents the complete system—from problem definition and design to implementation, testing, limitations, and future improvements—in a format suitable for diploma submission and viva voce examination.

---

## 3. PROBLEM STATEMENT

In many small and medium restaurants:

1. **Manual ordering** leads to miscommunication between customer, waiter, and kitchen.  
2. **No centralized record** of orders, revenue, or table occupancy exists.  
3. **Multiple hotels** under one owner are difficult to monitor without separate tools.  
4. **Staff access control** is weak—everyone cannot safely share one login.  
5. **Payment tracking** is inconsistent between cash, UPI, and card.  
6. **Customer experience** lacks modern contactless ordering options (especially post-COVID expectations).

There is a need for an affordable, customizable, web-based system that supports **multi-hotel management**, **role-based staff access**, **QR-based customer ordering**, and **online payment integration**.

---

## 4. OBJECTIVES

### 4.1 Primary Objectives

| # | Objective |
|---|-----------|
| 1 | Design and develop a web application for hotel/restaurant order management |
| 2 | Implement secure user authentication with Owner and Manager roles |
| 3 | Enable multi-hotel creation and manager assignment per hotel |
| 4 | Provide QR-code-based customer ordering without customer login |
| 5 | Integrate Razorpay for subscription and customer payments |
| 6 | Store all transactional data in MySQL with proper relationships |

### 4.2 Secondary Objectives

| # | Objective |
|---|-----------|
| 7 | Display analytics dashboard (revenue, orders, top items) |
| 8 | Support browser push notifications for order events |
| 9 | Generate and email PDF invoices to customers |
| 10 | Provide owner invite workflow for onboarding managers |

---

## 5. SCOPE OF PROJECT

### 5.1 In Scope

- User registration, login, email verification (production), password reset  
- Owner: hotels, invites, managers, subscriptions  
- Manager: dashboard, menu, tables, orders, settings  
- Customer: QR scan → register → menu → order → pay → feedback  
- Razorpay: hotel subscription + customer checkout  
- Push notifications via service worker  
- Soft-delete (paranoid) on major entities  

### 5.2 Out of Scope

- Native Android/iOS apps (web-only)  
- Inventory / stock management  
- Kitchen display system (KDS) hardware integration  
- Multi-language UI  
- Advanced AI recommendations  

---

## 6. EXISTING SYSTEM VS PROPOSED SYSTEM

| Aspect | Existing (Manual / Traditional) | Proposed (Rasops) |
|--------|--------------------------------|-------------------|
| Order taking | Waiter writes order | Customer orders via QR on phone |
| Menu updates | Reprint menus | Manager updates menu in app instantly |
| Multi-branch | Separate registers | One owner account, multiple hotels |
| Staff login | Shared credentials | Role-based Owner / Manager accounts |
| Payments | Cash / manual UPI | Razorpay + manual approval option |
| Reports | Manual registers | Dashboard with charts |
| Notifications | Verbal / phone calls | Browser push notifications |
| Data backup | Paper / local Excel | Centralized MySQL database |

---

## 7. SOFTWARE & HARDWARE REQUIREMENTS

### 7.1 Software Requirements

| Component | Requirement |
|-----------|-------------|
| Operating System | Windows 10/11, Linux, or macOS |
| Node.js | v18 or higher recommended |
| npm | Bundled with Node.js |
| MySQL | 5.7+ or 8.x (XAMPP acceptable for development) |
| Web Browser | Chrome / Edge (latest) for testing |
| Code Editor | VS Code / Cursor |
| Git | Optional, for version control |

### 7.2 Hardware Requirements (Minimum)

| Component | Specification |
|-----------|---------------|
| Processor | Intel i3 or equivalent |
| RAM | 8 GB |
| Storage | 10 GB free |
| Network | Internet for Razorpay and email (production) |

---

## 8. TECHNOLOGY STACK

| Layer | Technology | Purpose |
|-------|------------|---------|
| Frontend UI | React 18 | Component-based user interface |
| Routing | React Router v6 | Page navigation |
| State | Redux Toolkit + Redux Saga | Global state and async API calls |
| Forms | Formik + Yup | Validation |
| HTTP | Axios | API communication |
| UI Library | React Bootstrap | Layout and components |
| Charts | Recharts | Dashboard graphs |
| QR Display | qrcode.react | Generate table QR codes |
| Encryption (client) | crypto-js | Password encryption before API |
| Backend | Node.js + Express 4 | REST API server |
| ORM | Sequelize 6 | MySQL object mapping |
| Database | MySQL | Relational data storage |
| Auth | jsonwebtoken (JWT) | Session tokens |
| Email | Nodemailer + Gmail SMTP | Verification / invite emails |
| Payments | Razorpay SDK | Subscriptions and orders |
| PDF | pdf-lib | Invoice generation |
| Push | web-push | Browser notifications |
| Logging | Winston | Server logs |
| API Docs | Swagger UI (partial) | Endpoint documentation |

---

## 9. FULL ARCHITECTURE DIAGRAM

### 9.1 Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRESENTATION TIER                             │
│  React SPA (localhost:3000)                                      │
│  Pages │ Components │ Redux │ Services │ Service Worker          │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTPS / HTTP REST (JSON)
                             │ Authorization: Bearer JWT
┌────────────────────────────▼────────────────────────────────────┐
│                    APPLICATION TIER                              │
│  Node.js + Express (localhost:5000)                              │
│  Routes → Controllers → Services → Repositories                    │
│  Middleware: CORS, JSON, JWT Auth, Owner Role Check              │
└────────────────────────────┬────────────────────────────────────┘
                             │ Sequelize ORM
┌────────────────────────────▼────────────────────────────────────┐
│                    DATA TIER                                     │
│  MySQL Database: rasops                                           │
│  Tables: users, hotels, orders, menus, etc.                      │
└─────────────────────────────────────────────────────────────────┘

External Services:
  ├── Gmail SMTP (emails)
  ├── Razorpay API (payments)
  └── Web Push (notifications)
```

### 9.2 Request Flow (MVC-style)

```
User Action → React Component → Redux Saga → Service (axios)
    → Express Route → Controller → Service → Repository → MySQL
    → Response JSON → Saga → Redux State → UI Update
```

---

## 10. COMPLETE WORKING FLOW

### 10.1 System Startup

1. Start MySQL service.  
2. Run backend: `cd order-management-be && npm run dev` (port 5000).  
3. Run frontend: `cd order-management-fe && npm start` (port 3000).  
4. Backend runs `sequelize.sync()` to ensure tables exist.

### 10.2 Owner Lifecycle

```
Register → Login → Hotels (Add Hotel) → Invite Manager
→ Manager Signs Up → Assign Manager to Hotel
→ Subscription (Razorpay) → Check-In Hotel → View Dashboard
```

### 10.3 Manager Lifecycle

```
Login (with assigned hotelId) → Dashboard → Menu (categories + items)
→ Tables (add tables, show QR) → Orders (serve / pay / complete)
→ Settings (profile, payment onboarding)
```

### 10.4 Customer Lifecycle

```
Scan Table QR → /place/:token → Register (name, phone, email)
→ Browse Menu → Add to Cart → Place Order
→ View Status → Pay (Razorpay or manual) → Feedback
```

### 10.5 End-to-End Diagram

```mermaid
flowchart TB
    subgraph OwnerFlow
        O1[Signup/Login] --> O2[Create Hotel]
        O2 --> O3[Invite Manager]
        O3 --> O4[Assign Manager]
        O4 --> O5[Subscribe Hotel]
    end

    subgraph ManagerFlow
        M1[Login] --> M2[Setup Menu]
        M2 --> M3[Create Tables + QR]
        M3 --> M4[Monitor Orders]
    end

    subgraph CustomerFlow
        C1[Scan QR] --> C2[Register]
        C2 --> C3[Place Order]
        C3 --> C4[Payment]
    end

    O5 --> M1
    M3 --> C1
    C3 --> M4
```

---

## 11. FRONTEND EXPLANATION (SCREEN-BY-SCREEN)

| # | Screen | Route | Who | Main Purpose |
|---|--------|-------|-----|--------------|
| 1 | Login | `/`, `/login` | All | Email/password login |
| 2 | Signup | `/signup` | New users | Owner or invited manager registration |
| 3 | Forgot Password | `/forgot-password` | All | Request reset link |
| 4 | Reset Password | `/reset?token=` | All | Set new password from email link |
| 5 | Verify User | `/verify?token=` | New users | Email verification (production) |
| 6 | Hotels | `/hotels` | Owner | CRUD hotels, subscription, check-in |
| 7 | Invites | `/invites` | Owner | Send and manage manager invites |
| 8 | Managers | `/manager` | Owner | List/update/remove managers |
| 9 | Dashboard | `/dashboard` | Manager/Owner check-in | Analytics and KPIs |
| 10 | Menu | `/menu` | Manager | Categories and menu items |
| 11 | Tables | `/tables` | Manager | Add/remove tables, QR URL |
| 12 | Orders | `/orders` | Manager | Active and completed orders |
| 13 | Settings | `/settings` | Owner/Manager | Profile and preferences |
| 14 | Subscription | `/subscription` | Owner | Razorpay hotel plans |
| 15 | Order Placement | `/place/:token` | Customer | Full ordering experience |
| 16 | Not Found | `/404` | All | Invalid URL handler |

**Layout behaviour:**

- **Public layout:** No sidebar; used before login.  
- **Auth layout:** Navbar + Sidebar; requires `localStorage.token`.  
- **Sidebar** renders page content via React `<Outlet />`.

---

## 12. BACKEND EXPLANATION

### 12.1 Entry Point

- **File:** `order-management-be/src/index.js`  
- Calls `initDb()` then `app.listen(PORT)`.

### 12.2 Express Configuration

- **File:** `config/express.js`  
- JSON body parser, CORS for `http://localhost:3000`, mounts `/api` routes, Swagger at `/api-docs`.

### 12.3 Layer Responsibilities

| Layer | Responsibility | Example |
|-------|----------------|---------|
| **Routes** | Map HTTP method + path | `POST /api/hotel` |
| **Controllers** | Parse request, validate, send HTTP status | `hotel.controller.register` |
| **Services** | Business rules | Max 10 hotels per owner |
| **Repositories** | Database CRUD | `hotelRepo.save()` |
| **Models** | Table schema | `hotel.model.js` |

### 12.4 Middleware

| Middleware | Function |
|------------|----------|
| `authenticate` | Validates JWT; sets `req.user` |
| `ownerAuthentication` | Allows only `role === 'OWNER'` |

---

## 13. DATABASE EXPLANATION WITH TABLES

### 13.1 Entity Relationship (Simplified)

```
users ──┬── preferences (1:1)
        ├── invites (1:1 accepted user)
        ├── hotelUserRelations (1:N)
        ├── pushSubscriptions (1:1)
        ├── notifications (1:1)
        └── paymentGatewayEntities (1:1)

hotels ──┬── hotelUserRelations (1:N)
         ├── tables (1:N)
         ├── categories (1:N)
         ├── menus (1:N)
         ├── customers (1:N)
         └── subscriptions (1:1)

customers ──┬── orders (1:N)
              └── tables (1:1 active session)

categories ── menus (1:N)
menus ── orders (1:N)
```

### 13.2 Table Descriptions

| Table | Description | Key Columns |
|-------|-------------|-------------|
| **users** | Login accounts | id, firstName, lastName, email, phoneNumber, password, status (ACTIVE/INACTIVE), role (OWNER/MANAGER) |
| **preferences** | User settings | notification, payment, orders (ON/OFF enums) |
| **invites** | Pending manager invites | email, ownerId, status, userId |
| **hotels** | Property details | name, address, careNumber, openTime, closeTime |
| **hotelUserRelations** | Links users to hotels | userId, hotelId |
| **tables** | Physical tables | tableNumber, hotelId, customerId, status |
| **categories** | Menu sections | name, hotelId, order |
| **menus** | Food items | name, price, categoryId, hotelId, status |
| **customers** | Guest at table | name, email, phoneNumber, hotelId, feedback, rating |
| **orders** | Order line items | customerId, menuId, quantity, status, price |
| **subscriptions** | Hotel plan | hotelId, planName, endDate, subscriptionId |
| **paymentGatewayEntities** | Razorpay IDs | userId, accountId, productId, etc. |
| **notifications** | In-app alerts | userId, title, message, read status |
| **pushSubscriptions** | Browser push keys | userId, endpoint, keys |

All major tables use **paranoid delete** (`deletedAt`) for soft deletion.

---

## 14. API FLOW EXPLANATION

### 14.1 API Base URL

- Development: `http://localhost:5000/api`  
- Frontend config: `REACT_APP_BASE_URL` in `order-management-fe/.env`

### 14.2 Sample API Flow – Place Order

```
1. Customer: POST /api/order/customer     → Register guest at table
2. Customer: GET  /api/order/menu         → Fetch menu for hotel
3. Customer: POST /api/order              → Place order items
4. Customer: GET  /api/order/:customerId  → Poll order status
5. Customer: POST /api/checkout/payment     → Initiate Razorpay payment
6. Customer: POST /api/checkout/confirm     → Confirm payment webhook-style
7. Manager:   GET  /api/order/active/:tableId → See live orders
8. Manager:   PUT  /api/order/pending       → Mark served/cancelled
```

### 14.3 Authenticated vs Public Endpoints

| Type | Examples |
|------|----------|
| **Public** | `/user/register`, `/user/login`, `/order/customer`, `/order/menu`, `/checkout/payment` |
| **JWT required** | `/hotel`, `/menu`, `/table`, `/order/active`, `/user` (profile) |
| **Owner only** | `/user/invite`, `POST /hotel`, `GET /manager` |

---

## 15. AUTHENTICATION & LOGIN FLOW

### 15.1 Registration

1. User fills signup form (Formik + Yup).  
2. Password encrypted with **AES (crypto-js)** using `CRYPTO_SECRET_KEY`.  
3. `POST /api/user/register` with encrypted password.  
4. Backend decrypts → validates → saves user + preferences.  
5. **Production:** status `INACTIVE`, verification email sent.  
6. **Development:** status `ACTIVE`, email skipped (current project fix).

### 15.2 Login

1. Password encrypted on client.  
2. `POST /api/user/login`.  
3. Backend finds user, decrypts stored password, compares.  
4. Checks verification status (skipped in dev).  
5. For managers: checks hotel subscription not expired.  
6. Returns **JWT token** + encrypted role/hotel `data`.  
7. Stored in `localStorage`; axios adds `Authorization` header.

### 15.3 Session Protection

- No token → Auth routes redirect to `/`.  
- Invalid token → API returns error → localStorage cleared → redirect login.  
- Owner/Manager sidebars show different menu tabs.

---

## 16. FULL MODULE EXPLANATION

| Module | Frontend Page | Backend Service | Primary Tables |
|--------|---------------|-----------------|----------------|
| Auth | Login, Signup, Verify, Reset | user.service | users, preferences |
| Hotels | Hotels | hotel.service | hotels, hotelUserRelations, subscriptions |
| Invites | Invites | user.service (invite) | invites |
| Managers | Managers | manager.service | users, hotelUserRelations |
| Dashboard | Dashboard | hotel.service (dashboard) | orders, hotels, menus |
| Menu | Menu | menu.service | categories, menus |
| Tables | Tables | table.service | tables |
| Orders | Orders | order.service | orders, customers |
| Customer Order | OrderPlacement | order.service | customers, orders |
| Checkout | Subscription, PaymentActivation, Razorpay component | checkout.service | subscriptions, paymentGatewayEntities |
| Notifications | Navbar bell | notification.service | notifications, pushSubscriptions |
| Settings | Settings | user.service | users, preferences |

---

## 17. EVERY BUTTON EXPLANATION

### 17.1 Login Page (`/`)

| Button / Link | Action |
|---------------|--------|
| **Login** (submit) | Encrypts password → dispatches login → stores token → redirects |
| **Sign Up** | Navigates to `/signup` |
| **Forgot your password?** | Navigates to `/forgot-password` |

### 17.2 Signup Page

| Button / Link | Action |
|---------------|--------|
| **Submit** | Registers user; dev mode: immediate ACTIVE |
| **Login** (link) | Navigates to `/` |

### 17.3 Hotels Page (Owner)

| Button / Control | Action |
|------------------|--------|
| **Add Hotel** (+) | Opens modal with empty hotel form; loads assignable managers |
| **Create / Update** (modal) | Submits hotel to API |
| **Close** (modal) | Closes form without save |
| **Check-In** (row menu) | Sets selected hotel in localStorage; opens Dashboard if subscription valid |
| **Subscription** (row menu) | Opens `/subscription` for that hotel |
| **Edit** (row menu) | Opens modal with hotel data pre-filled |
| **Delete** (row menu) | Opens confirmation modal → deletes hotel |

### 17.4 Invites Page

| Button | Action |
|--------|--------|
| **Send Invite** | POST invite email to entered address |
| **Delete** (row) | Removes pending invite after confirmation |

### 17.5 Managers Page

| Button | Action |
|--------|--------|
| **Edit** (row) | Opens modal to change assigned hotel |
| **Delete** (row) | Removes manager assignment / manager record |
| **Update** (modal) | Saves hotel assignment changes |

### 17.6 Dashboard Page

| Element | Action |
|---------|--------|
| *(No action buttons)* | Auto-loads stats when `globalHotelId` is set; displays KPI cards and charts |

### 17.7 Menu Page

| Button | Action |
|--------|--------|
| **Add Category** | Modal to create menu category |
| **Add Menu Item** | Modal to add dish under selected category |
| **Edit Category / Item** | Pre-filled update modal |
| **Delete Category / Item** | Removes selected records |
| **Category selector** | Filters menu items list |

### 17.8 Tables Page

| Button | Action |
|--------|--------|
| **Table dropdown** | Select table to show QR |
| **Add Tables** | Modal: enter count → creates multiple tables |
| **Remove Tables** | Modal: enter count → removes tables |
| **QR Code area** | Displays URL for customer ordering |

### 17.9 Orders Page

| Button | Action |
|--------|--------|
| **Table selector** | Load active orders for table |
| **Serve** (order item) | Marks order as SERVED |
| **Cancel** (order item) | Marks order as CANCELLED |
| **Approve** (payment modal) | Confirms manual customer payment |
| **Completed orders table** | Pagination, sort, filter |

### 17.10 Settings Page

| Button | Action |
|--------|--------|
| **Edit icon (pencil)** | Opens profile update modal |
| **Activate Payment** | Opens 3-step Razorpay onboarding wizard |
| **Update** (modal) | Saves name/password/preferences |

### 17.11 Customer Order Page (`/place/:token`)

| Button | Action |
|--------|--------|
| **Register / Submit** | Creates customer session for table |
| **Add to cart** | Adds menu item |
| **Place Order** | Submits order to kitchen |
| **Pay Now** | Opens Razorpay checkout |
| **Submit Feedback** | Sends rating and comment |

### 17.12 Navbar (Global)

| Button | Action |
|--------|--------|
| **Notification bell** | Shows notification list |
| **Logout** | Clears session, unsubscribes push |

---

## 18. HOTELS MODULE – DEEP EXPLANATION

### 18.1 Purpose

Allows the **Owner** to create and manage hotel properties, link managers, purchase subscriptions, and enter “manager view” for a selected hotel.

### 18.2 Frontend Files

- `pages/Hotels/index.jsx`  
- `store/slice/hotel.slice.js`  
- `store/sagas/hotel.saga.js`  
- `services/hotel.service.js`  
- `validations/hotel.js`

### 18.3 Add Hotel – Step by Step

| Step | Layer | What Happens |
|------|-------|--------------|
| 1 | UI | Click **Add Hotel** → `setHotelFormData(createOptions)` |
| 2 | UI | Modal opens; `getAssignableManagerRequest()` loads managers |
| 3 | UI | User submits form → `createHotelRequest(payload)` |
| 4 | Saga | `POST /api/hotel` with JWT |
| 5 | Controller | `registerationValidation(body)` |
| 6 | Service | Check owner has &lt; 10 hotels |
| 7 | DB | Insert into `hotels` |
| 8 | DB | Insert `hotelUserRelations` for owner + selected managers |
| 9 | UI | Toast success; refresh hotel list |

### 18.4 Business Rules

- Maximum **10 hotels** per owner.  
- Subscription required for **Check-In** to dashboard (valid `endDate`).  
- Deleting hotel removes associated data (soft delete where implemented).

---

## 19. INVITES MODULE – DEEP EXPLANATION

### 19.1 Purpose

Owner invites a person by email to join as **Manager**.

### 19.2 Flow

1. Owner enters email on Invites page → **Send Invite**.  
2. Backend creates row in `invites` (status PENDING).  
3. Email sent with link: `/signup?token=<encrypted>` containing email, inviteId, expiry.  
4. Invitee opens link → Signup form pre-fills email (disabled field).  
5. On register, `invite` id sent → backend marks invite ACCEPTED and sets role MANAGER.

### 19.3 API Endpoints

- `POST /api/user/invite`  
- `GET /api/user/invite` (paginated list)  
- `DELETE /api/user/invite/:id`

---

## 20. MANAGERS MODULE – DEEP EXPLANATION

### 20.1 Purpose

View all registered managers, assign them to a hotel, update assignment, or remove.

### 20.2 Key Operations

| Operation | API | Effect |
|-----------|-----|--------|
| List | `GET /api/manager` | Returns managers with hotel info |
| Update | `PUT /api/manager/:id` | Changes `hotelUserRelations` |
| Remove | `DELETE /api/manager/:id` | Removes manager link |
| Assignable | `GET /api/manager/assignable` | Managers not yet on a hotel (for hotel form dropdown) |

---

## 21. SETTINGS MODULE – DEEP EXPLANATION

### 21.1 Profile Section

Displays: Rasops ID, name, email, phone, role.

### 21.2 Update Modal

- Edit first/last name  
- Optional new password (encrypted)  
- Toggle **notification** preference (ON/OFF)  
- Toggle **payment** preference for customer online pay (ON/OFF)  
- Toggle **orders** preference (manager orders page auto-enable)

### 21.3 Payment Activation Wizard

Embedded `PaymentActivation` page (3 steps):

1. **Business details** – legal name, PAN, GST, address → `POST /checkout/business`  
2. **Stakeholder details** – director info → `POST /checkout/stakeholder`  
3. **Bank account** – IFSC, account number → `POST /checkout/account`  

Creates Razorpay linked account for receiving customer payments.

---

## 22. DASHBOARD MODULE – DEEP EXPLANATION

### 22.1 Purpose

Visual summary of hotel performance for selected `globalHotelId`.

### 22.2 Data Displayed

| Card / Chart | Meaning |
|--------------|---------|
| Total Orders | Count of orders |
| Managers | Managers linked to hotel |
| Tables | Table count |
| Sale / Revenue | Financial totals |
| Menu Items | Active dishes |
| Today / Week / Year revenue | Time-based income |
| Bar / Line / Pie charts | Revenue trends and top 5 items |

### 22.3 API

- `GET /api/hotel/dashboard/:hotelId`  
- Requires authentication; aggregates from orders, menus, tables.

---

## 23. MENU MODULE – DEEP EXPLANATION

### 23.1 Structure

Two-level menu:

1. **Categories** (e.g., Starters, Main Course)  
2. **Menu Items** (dishes with price, availability status)

### 23.2 Operations

| Action | API |
|--------|-----|
| Create category | `POST /api/menu/category` |
| List categories | `GET /api/menu/category/:hotelId` |
| Create item | `POST /api/menu` |
| List items | `GET /api/menu/:categoryId` |
| Update / Delete | `PUT` / `DELETE` endpoints |

Validation prevents duplicate category names and duplicate item names within category.

---

## 24. TABLES & QR MODULE – DEEP EXPLANATION

### 24.1 Purpose

Represent physical restaurant tables and generate customer ordering URLs.

### 24.2 QR Generation Logic

```javascript
// Conceptual flow (Tables page)
token = AES.encrypt({ tableId }, CRYPTO_SECRET)
URL = APP_URL + "/place/" + encodeURIComponent(token)
// QRCodeSVG renders URL
```

### 24.3 Table Operations

| Action | API | Notes |
|--------|-----|-------|
| Add tables | `POST /api/table/:hotelId` | Body: `{ count: N }` |
| List tables | `GET /api/table/:hotelId` | Optional filter |
| Remove tables | `DELETE /api/table/:hotelId` | Removes by count |

When customer opens URL, backend resolves table → hotel → menu.

---

## 25. ORDERS MODULE – DEEP EXPLANATION

### 25.1 Active Orders

- Manager selects table.  
- `GET /api/order/active/:tableId` returns pending items.  
- Buttons: **Serve** / **Cancel** → `PUT /api/order/pending`.

### 25.2 Completed Orders

- Paginated table of past customers with feedback, rating, bill.  
- `GET /api/order/completed/:hotelId`.

### 25.3 Payment Request Handling

When customer requests manual payment, service worker message opens modal; manager clicks **Approve** → `POST /api/checkout/confirm`.

### 25.4 Order Status Values

| Status | Meaning |
|--------|---------|
| PENDING | Kitchen / service pending |
| SERVED | Delivered to customer |
| CANCELLED | Order cancelled |

---

## 26. PAYMENT FLOW (RAZORPAY)

### 26.1 Hotel Subscription (Owner)

1. Owner opens Subscription page from Hotels.  
2. Selects monthly/yearly plan.  
3. `POST /api/checkout/subscribe` creates Razorpay subscription.  
4. Frontend Razorpay checkout opens.  
5. `POST /api/checkout/success` records subscription in `subscriptions` table.

### 26.2 Customer Order Payment

1. Customer places order.  
2. If payment preference ON → `POST /api/checkout/payment`.  
3. Razorpay order created; customer pays.  
4. `POST /api/checkout/confirm` verifies signature and marks paid.  
5. Invoice PDF emailed via `email.service`.

### 26.3 Manual Payment

- Customer requests payment approval.  
- Manager receives notification → approves in Orders module.

---

## 27. NOTIFICATIONS SYSTEM

### 27.1 Components

| Part | Technology |
|------|------------|
| Service Worker | `public/serviceWorker.js` |
| Push API | web-push (backend) |
| In-app list | `notifications` table + Navbar UI |

### 27.2 Notification Actions

| Action | Trigger |
|--------|---------|
| CUSTOMER_REGISTERATION | Guest registers at table |
| ORDER_PLACEMENT | New order placed |
| ORDER_SERVED | Item served |
| PAYMENT_REQUEST | Customer wants manual pay approval |
| ONLINE_PAYMENT_CONFIRMED | Razorpay success |

### 27.3 Known Issue

`initNotifications()` is **commented out** in `index.js`—VAPID keys may not initialize on server start; push may fail until enabled.

---

## 28. FILE STRUCTURE EXPLANATION

```
Rasops-bug-fixes/
├── README.md
├── RASOPS_DIPLOMA_PROJECT_REPORT.md    ← This document
├── order-management-fe/                 ← React frontend
└── order-management-be/                 ← Node backend
```

---

## 29. FOLDER-BY-FOLDER CODE EXPLANATION

### 29.1 Frontend (`order-management-fe/src`)

| Folder | Explanation |
|--------|-------------|
| `api/` | Axios instance, request/response interceptors, JWT attachment |
| `assets/styles/` | CSS for pages (login, menu, orders, etc.) |
| `components/` | Reusable UI: Sidebar, Table, Modal, Charts, MenuCard |
| `config/` | Frontend environment variables |
| `pages/` | Full-screen views mapped to routes |
| `routes/` | PublicRoutes vs AuthRoutes split |
| `services/` | One function per API call |
| `store/slice/` | Redux state reducers |
| `store/sagas/` | Async workflows calling services |
| `store/types/` | Action name constants |
| `utils/` | Role tabs, order status constants, helpers |
| `validations/` | Yup schemas for forms |

### 29.2 Backend (`order-management-be/src`)

| Folder | Explanation |
|--------|-------------|
| `config/` | Database, Express, email, env, logger |
| `api/routes/` | Express routers per domain |
| `api/controllers/` | HTTP request handlers |
| `api/services/` | Business logic |
| `api/repositories/` | Sequelize queries |
| `api/models/` | Table definitions + associations |
| `api/middlewares/` | JWT and role checks |
| `api/validations/` | Joi schemas |
| `api/templates/` | HTML email templates |
| `api/tests/` | Jest unit tests |

---

## 30. IMPORTANT CODE SNIPPETS WITH MEANING

### 30.1 JWT Middleware (Backend)

```javascript
// api/middlewares/auth.js (concept)
const token = req.headers.authorization?.split(' ')[1];
const decoded = jwt.verify(token, env.jwtSecret);
req.user = decoded;  // { id, role, firstName, ... }
```

**Meaning:** Every protected API knows who is calling.

### 30.2 Password Encryption (Frontend)

```javascript
const enpass = CryptoJS.AES.encrypt(values.password, env.cryptoSecret).toString();
```

**Meaning:** Plain password never sent over network; backend decrypts with same secret.

### 30.3 Redux Saga Pattern

```javascript
function* createHotelRequestSaga(action) {
    yield service.create(action.payload);
    yield put(getHotelRequest());  // refresh list
}
```

**Meaning:** UI dispatches action → saga calls API → updates store → UI re-renders.

### 30.4 Hotel Creation (Backend)

```javascript
const hotel = { id: uuidv4(), name, address, ... };
await hotelRepo.save(hotel);
await hotelUserRelationRepo.save([{ userId: ownerId, hotelId: hotel.id }]);
```

**Meaning:** Hotel record plus owner link created together.

---

## 31. TESTING & RESULTS

### 31.1 Backend Unit Tests (Jest)

| Test File | Coverage Area |
|-----------|---------------|
| `auth.test.js` | Register validation, login, verify, reset |
| `hotel.test.js` | Hotel create/update/list |
| `invite.test.js` | Invite CRUD |

**Run command:** `cd order-management-be && npm test`

### 31.2 Manual Testing Performed

| Test Case | Expected | Result |
|-----------|----------|--------|
| User registration (dev) | ACTIVE user, no email block | Pass |
| Login without verification (dev) | JWT returned | Pass |
| Add hotel | Hotel in list | Pass |
| API register + login curl | 201 + 200 | Pass |
| Email send (no SMTP) | Registration still succeeds (dev) | Pass |

### 31.3 Frontend Tests

- `signup.test.js`, `login.test.js` exist under `src/tests/` (React Testing Library).

---

## 32. PROBLEMS FACED AND FIXES

| # | Problem | Cause | Fix Applied |
|---|---------|-------|-------------|
| 1 | Signup failed after submit | Email SMTP failed after DB insert; retry caused duplicate email | Transaction + dev email skip; resend logic for unverified users |
| 2 | Login “Email not verified” in dev | Users created as INACTIVE | Dev mode: ACTIVE on register; auto-activate on login |
| 3 | Backend not starting | MySQL not running | Start XAMPP/MySQL service |
| 4 | `EADDRINUSE` port 5000 | Old node process running | Kill process on port 5000 |
| 5 | Password validation failed | Crypto key mismatch FE/BE | Same `CRYPTO_SECRET_KEY` in both `.env` files |
| 6 | Push notifications not working | `initNotifications()` commented | Documented; enable for production |
| 7 | PowerShell `&&` error | PS version syntax | Use `;` instead of `&&` |

---

## 33. ADVANTAGES

1. **Contactless ordering** via QR codes.  
2. **Multi-hotel** management from one owner account.  
3. **Role separation** improves security vs shared login.  
4. **Real-time orders** reduce communication delay.  
5. **Integrated payments** via Razorpay.  
6. **Analytics dashboard** supports business decisions.  
7. **Modern stack** (React + Node) is industry-relevant.  
8. **Scalable architecture** (API can serve mobile apps later).

---

## 34. LIMITATIONS

1. Requires **internet** and running MySQL server.  
2. **Email** depends on Gmail SMTP configuration.  
3. **Razorpay** needs valid API keys for real payments.  
4. **CORS** hardcoded to localhost:3000 only.  
5. **Swagger** documents only subset of APIs.  
6. **No native mobile app**.  
7. **sequelize.sync** on startup not ideal for production migrations.  
8. Some **notification preference** code paths have naming bugs.  
9. Manager can access some routes without strict manager-only middleware.  
10. Maximum **10 hotels** per owner (by design).

---

## 35. FUTURE SCOPE

1. Native **Android/iOS** apps using same REST API.  
2. **Kitchen Display System** screen for chefs.  
3. **Inventory management** linked to menu items.  
4. **Multi-language** menu support.  
5. **WhatsApp/SMS** order notifications.  
6. **Docker** deployment and cloud hosting (AWS/Azure).  
7. **Proper migrations** (Sequelize CLI) instead of sync.  
8. **Admin super-user** panel for platform owner.  
9. **Table reservation** booking module.  
10. **AI-based** sales forecasting on dashboard data.

---

## 36. VIVA QUESTIONS & ANSWERS

**Q1. What is Rasops?**  
**A:** Rasops is a web-based restaurant/hotel management system for owners, managers, and customers using QR-based ordering.

**Q2. Which architecture is used?**  
**A:** Three-tier: React (presentation), Node/Express (application), MySQL (data).

**Q3. What is JWT?**  
**A:** JSON Web Token—a signed string stored after login used to authenticate API requests.

**Q4. Why encrypt password on frontend?**  
**A:** To avoid sending plain text over HTTP; backend decrypts with shared secret before hashing/storage.

**Q5. Difference between Owner and Manager?**  
**A:** Owner manages hotels, invites, subscriptions. Manager runs menu, tables, orders for assigned hotel.

**Q6. How does QR ordering work?**  
**A:** Table ID is encrypted into URL; customer opens `/place/token`, registers, and orders without login.

**Q7. Which database tables store orders?**  
**A:** `orders` table linked to `customers` and `menus`.

**Q8. What is Sequelize?**  
**A:** ORM that maps JavaScript objects to MySQL tables.

**Q9. What is Redux Saga?**  
**A:** Middleware that handles async operations (API calls) in response to Redux actions.

**Q10. How is Razorpay integrated?**  
**A:** Backend creates Razorpay orders/subscriptions; frontend opens checkout; confirm endpoint verifies payment.

**Q11. What happens when Add Hotel is clicked?**  
**A:** Modal opens → form submit → POST /api/hotel → hotel + owner relation saved in MySQL.

**Q12. What is CORS?**  
**A:** Cross-Origin Resource Sharing—browser security; backend allows frontend origin to call APIs.

**Q13. What are order statuses?**  
**A:** PENDING, SERVED, CANCELLED.

**Q14. Why MySQL over MongoDB here?**  
**A:** Relational data (users, hotels, orders) fits tables and foreign keys naturally.

**Q15. What was the signup bug you fixed?**  
**A:** User saved to DB but email failed, causing duplicate error on retry; fixed with transactions and dev-mode skip.

---

## 37. CONCLUSION

The **Rasops** project successfully demonstrates a complete **full-stack restaurant management solution** integrating modern web technologies. It solves real operational problems—manual ordering, weak multi-branch control, and payment tracking—through a structured, role-based application.

The system provides distinct experiences for **owners**, **managers**, and **customers**, with QR ordering as the standout feature. Integration with **JWT authentication**, **MySQL persistence**, and **Razorpay payments** shows practical industry-aligned implementation.

While limitations exist (email dependency, partial push setup, local-only CORS), the project forms a strong foundation for future enhancements such as mobile apps and inventory modules.

This report, together with the working source code, fulfils the requirements of a **professional diploma-level project** and prepares the student for technical viva and demonstration.

---

<br>

**— End of Report —**

*Document generated for: Rasops Restaurant Management System*  
*Format: Diploma Project Report | Printable PDF ready*  
*Fill bracketed fields [Your Name], [College], [Guide] before submission.*
