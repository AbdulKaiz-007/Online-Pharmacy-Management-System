# PharmaDirect - Online Pharmacy Management System

A premium, modern web application for managing an online pharmacy, built with Next.js, Prisma, and TailwindCSS.

## 🚀 Features

- **Medicine Catalog**: Browse medicines by category with real-time stock status.
- **Secure Checkout**: Support for Cash on Delivery and **UPI Payments** (with QR scan simulation).
- **Order Tracking**: Premium visual timeline to track medicine delivery status.
- **Admin Dashboard**: Comprehensive inventory and order management for administrators and pharmacists.
- **Responsive Design**: Stunning UI optimized for mobile and desktop using Framer Motion.

## 🛠️ Tech Stack

- **Framework**: Next.js 14+ (App Router)
- **Database**: Prisma with SQLite
- **Styling**: TailwindCSS 4.0
- **Animations**: Framer Motion
- **Icons**: Lucide React

## 📦 Getting Started

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd DBT
```

### 2. Install dependencies
```bash
npm install
```

### 3. Database Setup (Prisma)
Initialize the SQLite database and generate the Prisma Client:
```bash
npx prisma migrate dev --name init
```

### 4. Seed the Database
Populate the database with initial medicine categories, products, and admin users:
```bash
npm run seed
```

### 5. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the live application.

## 📁 Project Structure

- `src/app`: Next.js App Router for pages and API routes.
- `src/components`: Reusable UI components and layouts.
- `src/context`: Global state management (Cart, etc.).
- `prisma`: Database schema and seed scripts.
- `public`: Static assets including product images and payment QR codes.

## 📄 License
This project is for educational purposes.
