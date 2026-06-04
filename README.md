# React Redux E-commerce SPA

Frontend application for an e-commerce platform built with **React**, **Vite**, **Redux Toolkit**, **React Router** and **Tailwind CSS**.

This project provides the client-side interface for a full-stack e-commerce system connected to a service-oriented Django backend through an API Gateway.

---

## Table of Contents

* [Overview](#overview)
* [Main Features](#main-features)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Application Modules](#application-modules)
* [State Management](#state-management)
* [API Communication](#api-communication)
* [Environment Variables](#environment-variables)
* [Requirements](#requirements)
* [Installation](#installation)
* [Running the Project](#running-the-project)
* [Available Scripts](#available-scripts)
* [Backend Connection](#backend-connection)
* [Authentication Flow](#authentication-flow)
* [Cart and Checkout Flow](#cart-and-checkout-flow)
* [Private Routes](#private-routes)

---

## Overview

This project is a Single Page Application for an e-commerce platform. It allows users to browse products, manage a shopping cart, complete a checkout flow, authenticate, and access private dashboard sections depending on their permissions.

The frontend communicates with a backend API exposed through an Nginx API Gateway.

Related backend repository:

```txt
service-oriented-ecommerce-api
```

General flow:

```txt
React SPA
   |
   v
API Gateway
   |
   +--> Users Service
   |
   +--> Core Service
```

---

## Main Features

* React Single Page Application.
* Vite development environment.
* Redux Toolkit global state management.
* React Router navigation.
* Public and private routes.
* Role-based route protection.
* Login page.
* Register page.
* Password recovery flow.
* Product listing.
* Product management dashboard.
* Category management dashboard.
* User management dashboard.
* Order management dashboard.
* Shopping cart.
* Checkout flow.
* Checkout success page.
* Profile page.
* Integration module.
* API service wrapper.
* Local storage and session storage services.
* JWT token handling.
* Custom headers for API Gateway communication.
* Responsive interface with Tailwind CSS.

---

## Tech Stack

### Frontend

* React
* Vite
* JavaScript
* Redux Toolkit
* React Redux
* React Router DOM
* Tailwind CSS

### Development Tools

* ESLint
* npm
* Git
* GitHub

### Backend Communication

* REST API
* JWT authentication
* API Gateway headers

---

## Project Structure

General structure:

```txt
.
├── public
├── src
│   ├── assets
│   ├── common
│   │   └── utils
│   ├── config
│   ├── layouts
│   ├── modules
│   │   ├── public
│   │   └── private
│   ├── router
│   ├── services
│   ├── store
│   │   └── slices
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── .env.example
├── package.json
├── vite.config.js
└── eslint.config.js
```

Important folders:

```txt
src/modules/public
```

Contains public pages such as home, login, register, cart, checkout and password recovery.

```txt
src/modules/private
```

Contains protected dashboard pages such as products, categories, users, orders, profile and integration.

```txt
src/router
```

Contains routing configuration, private route validation and role-based route protection.

```txt
src/services
```

Contains reusable services for API requests, local storage and session storage.

```txt
src/store
```

Contains Redux Toolkit store configuration and application slices.

---

## Application Modules

### Public Modules

The public side of the application includes:

* Home page.
* Login.
* Register.
* Password recovery.
* Password reset confirmation.
* Shopping cart.
* Checkout.
* Checkout success.
* Not found page.

These pages can be accessed without entering the private dashboard, although some actions may require authentication depending on the business rules.

---

### Private Modules

The private dashboard includes:

* Dashboard.
* Products.
* Categories.
* Orders.
* Users.
* Profile.
* Integration.

These pages are protected and require authentication.

Some routes may also require specific roles or permissions.

---

## State Management

Redux Toolkit is used to manage global state across the application.

Main state areas include:

```txt
auth
products
users
orders
categories
integration
cart
checkout
```

Redux is used to centralize important application data such as:

* Logged-in user.
* Authentication token.
* Product data.
* Category data.
* Cart items.
* Checkout state.
* Dashboard data.
* Orders.
* Integration status.

---

## API Communication

The application uses a reusable API service to centralize HTTP requests.

The API service handles:

* Base API URL.
* Request methods.
* JSON request body.
* Query parameters.
* Custom headers.
* JWT Authorization header.
* API timeout.
* Response parsing.
* Error handling.

Typical headers sent to the backend:

```txt
Content-Type: application/json
x-api-key: <api-key>
x-origin: <origin>
Authorization: Bearer <token>
```

The `Authorization` header is included when the user is authenticated and an access token exists.

---

## Environment Variables

Create a `.env` file in the project root.

Example:

```env
VITE_APP_NAME=SPA ReactJS
VITE_APP_NAMESPACE=spa-reactjs
VITE_APP_ENV=development

VITE_API_BASE_URL=http://localhost:8080
VITE_API_TIMEOUT=10000

VITE_API_KEY=your-api-key
VITE_API_ORIGIN=spa-reactjs
```

Important variables:

```txt
VITE_API_BASE_URL
```

Defines the backend API Gateway URL.

Example:

```env
VITE_API_BASE_URL=http://localhost:8080
```

```txt
VITE_API_KEY
```

API key sent to the gateway using the `x-api-key` header.

```txt
VITE_API_ORIGIN
```

Origin identifier sent to the gateway using the `x-origin` header.

Do not commit real production API keys.

---

## Requirements

Before running the project, install:

* Node.js
* npm
* Git

Recommended version:

```txt
Node.js 20 or later
```

Check your versions:

```bash
node -v
npm -v
git --version
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/react-redux-ecommerce-spa.git
cd react-redux-ecommerce-spa
```

If the project is inside a nested folder, enter the frontend folder:

```bash
cd spa-reactjs-nelson
```

Install dependencies:

```bash
npm install
```

Create the environment file:

```bash
cp .env.example .env
```

If `.env.example` does not exist yet, create `.env` manually using the example from this README.

---

## Running the Project

Start the development server:

```bash
npm run dev
```

Vite usually starts the app at:

```txt
http://localhost:5173
```

Open the application in the browser:

```txt
http://localhost:5173
```

---

## Available Scripts

Run development server:

```bash
npm run dev
```

Build production files:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

Run linting:

```bash
npm run lint
```

---

## Backend Connection

This frontend is designed to work with the backend API Gateway.

Expected backend repository:

```txt
service-oriented-ecommerce-api
```

Expected backend base URL:

```txt
http://localhost:8080
```

Expected gateway routes:

```txt
/user/api/v1/
/core/api/v1/
```

Before testing login, dashboard, products, cart or checkout, make sure the backend is running.

Backend startup example:

```bash
cd service-oriented-ecommerce-api
docker compose up --build
```

Then start the frontend:

```bash
cd react-redux-ecommerce-spa
npm run dev
```

---

## Authentication Flow

General authentication flow:

```txt
User enters credentials
        |
        v
Frontend sends login request
        |
        v
Backend validates credentials
        |
        v
Backend returns JWT tokens
        |
        v
Frontend stores token
        |
        v
Protected requests include Authorization header
```

Protected request example:

```txt
Authorization: Bearer <access_token>
```

The application uses authentication state to control private routes and dashboard access.

---

## Cart and Checkout Flow

General cart and checkout flow:

```txt
User browses products
        |
        v
User adds products to cart
        |
        v
Cart state is updated
        |
        v
User continues to checkout
        |
        v
Checkout data is submitted
        |
        v
Order is created or processed by backend
        |
        v
User is redirected to checkout success page
```

The cart and checkout logic is managed using frontend state and backend API calls.

---

## Private Routes

The application includes protected routes for authenticated users.

Private sections may include:

* Dashboard.
* Products.
* Categories.
* Orders.
* Users.
* Profile.
* Integration.

The route system validates whether the user is authenticated before allowing access to private pages.

Some routes may also validate user roles or permissions.