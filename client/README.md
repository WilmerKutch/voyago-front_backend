# Voyago - Travel Booking Platform

<div align="center">

**A comprehensive travel and tour booking platform with multi-role management system**

[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9.5-blue.svg)](https://www.typescriptlang.org/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-1.9.5-purple.svg)](https://redux-toolkit.js.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3.2-38B2AC.svg)](https://tailwindcss.com/)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [User Roles](#user-roles)
- [Key Functionalities](#key-functionalities)
- [Environment Configuration](#environment-configuration)
- [Contributing](#contributing)

---

## 🌟 Overview

**Voyago** is a full-featured travel booking platform that connects travelers with tour agents. The platform supports three distinct user roles (Users, Agents, and Admins), each with specific capabilities and dashboards. Built with modern React and TypeScript, it offers a seamless experience for browsing, booking, and managing travel packages.

---

## ✨ Features

### For Users
- 🔐 **Authentication**: Email/Password and Google OAuth login
- 🔍 **Search & Browse**: Advanced search and filtering for tour packages
- 📦 **Package Details**: Comprehensive tour information with images and itineraries
- 💳 **Secure Payments**: Stripe integration for safe online transactions
- 📱 **User Profile**: Manage personal information and view booking history
- 💬 **Community Chat**: Real-time chat with Socket.IO for traveler communities
- 🔔 **Alert System**: Receive notifications about bookings and updates
- 🔑 **Password Recovery**: Email-based OTP verification for password reset

### For Agents
- 📊 **Dashboard**: Analytics and statistics for bookings and revenue
- 📦 **Package Management**: Create, edit, and manage tour packages
- 🏷️ **Category Management**: Organize tours by categories
- 📋 **Booking Management**: View and manage all bookings
- 📈 **Sales Charts**: Visual representation of sales data
- 👤 **Profile Management**: Update agent information and credentials
- 🔔 **Alert Creation**: Send notifications to users about tours

### For Admins
- 👥 **User Management**: View, block, and manage all users
- 🏢 **Agent Management**: Verify, approve, and manage travel agents
- 📊 **Analytics Dashboard**: Platform-wide statistics and insights
- 💰 **Revenue Tracking**: Monitor platform revenue and transactions
- 📈 **Booking Statistics**: View overall booking trends
- ✅ **Agent Verification**: Approve new agent registrations

---

## 🛠️ Tech Stack

### Frontend Framework
- **React** 18.2.0 - UI library
- **TypeScript** 4.9.5 - Type-safe development
- **React Router DOM** 6.13.0 - Client-side routing

### State Management
- **Redux Toolkit** 1.9.5 - Global state management
- **React Redux** 8.1.1 - React bindings for Redux
- **Redux Thunk** 2.4.2 - Async middleware

### UI & Styling
- **Tailwind CSS** 3.3.2 - Utility-first CSS framework
- **Material-UI (MUI)** 5.13.5 - Component library
- **Material Tailwind** 2.0.4 - Tailwind-based components
- **Flowbite React** 0.4.7 - Additional UI components
- **Styled Components** 5.3.11 - CSS-in-JS styling
- **Heroicons** 2.0.18 - Icon library

### Forms & Validation
- **Formik** 2.4.2 - Form management
- **Yup** 1.2.0 - Schema validation

### Data Visualization
- **ApexCharts** 3.41.0 - Interactive charts
- **React ApexCharts** 1.4.1 - React wrapper for ApexCharts

### HTTP & Real-time Communication
- **Axios** 1.4.0 - HTTP client with interceptors
- **Socket.IO Client** 4.7.1 - Real-time bidirectional communication

### Payment Integration
- **Stripe React** 2.1.1 - Payment processing
- **Stripe.js** 1.54.1 - Stripe SDK

### Authentication
- **React OAuth Google** 0.11.0 - Google authentication

### UI Enhancements
- **React Toastify** 9.1.3 - Toast notifications
- **React Spinners** 0.13.8 - Loading indicators
- **Moment.js** 2.29.4 - Date manipulation
- **Timeago.js** 4.0.0-beta.3 - Time formatting

### Testing
- **Jest** - Unit testing
- **React Testing Library** - Component testing

---

## 📁 Project Structure

```
client/
├── public/                      # Static assets
│   ├── index.html
│   ├── manifest.json
│   └── assets/svg/
├── src/
│   ├── API/                     # API type definitions
│   │   └── type/               # TypeScript interfaces
│   ├── components/
│   │   ├── admin/              # Admin-specific components
│   │   │   ├── Body/
│   │   │   │   ├── AdminComponents/
│   │   │   │   ├── Charts/
│   │   │   │   ├── pages/      # Admin pages
│   │   │   │   └── Tables/
│   │   │   ├── Layout/         # Admin layout wrapper
│   │   │   └── Login/          # Admin login
│   │   ├── agent/              # Agent-specific components
│   │   │   ├── agentComponents/
│   │   │   ├── Charts/         # Sales & analytics charts
│   │   │   ├── Layout/         # Agent layout wrapper
│   │   │   ├── Login/
│   │   │   ├── Pages/          # Agent dashboard pages
│   │   │   └── Signup/
│   │   ├── user/               # User-facing components
│   │   │   ├── chat/           # Community chat
│   │   │   ├── Footer/
│   │   │   ├── forgotPassword/ # Password recovery flow
│   │   │   ├── Login/
│   │   │   ├── Modals/         # Various modal dialogs
│   │   │   ├── Navbar/
│   │   │   ├── Pages/          # Main user pages
│   │   │   ├── payment/        # Stripe payment integration
│   │   │   └── Signup/
│   │   ├── common/             # Shared components
│   │   └── Shimmer/            # Loading skeletons
│   ├── features/
│   │   ├── axios/              # API configuration
│   │   │   ├── api/            # API calls (admin, agent, user)
│   │   │   └── interceptors/   # Axios interceptors
│   │   └── redux/
│   │       ├── app/            # Redux store
│   │       ├── reducers/       # Root reducers
│   │       └── slices/         # Redux slices
│   ├── App.tsx                 # Main app component
│   ├── router.tsx              # Route configuration
│   ├── config.ts               # API endpoints & configs
│   └── index.tsx               # Entry point
├── build/                      # Production build
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Git**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/voyago.git
   cd voyago/client
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Create a `.env` file in the root directory and add:
   ```env
   REACT_APP_API_URL=your_backend_api_url
   REACT_APP_STRIPE_PUBLIC_KEY=your_stripe_public_key
   REACT_APP_GOOGLE_CLIENT_ID=your_google_oauth_client_id
   REACT_APP_SOCKET_URL=your_socket_server_url
   ```

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   
   Navigate to `http://localhost:3000`

---

## 📜 Available Scripts

### `npm start`
Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm test`
Launches the test runner in interactive watch mode

### `npm run build`
Builds the app for production to the `build` folder

### `npm run eject`
⚠️ **One-way operation** - Ejects from Create React App configuration

---

## 👥 User Roles

### 1. **Regular Users**
- Browse and search tour packages
- Book tours with secure payments
- Manage profile and bookings
- Join community chats
- Receive alerts and notifications

### 2. **Travel Agents**
- Create and manage tour packages
- Organize packages by categories
- View booking analytics
- Track revenue and sales
- Send alerts to users

### 3. **Platform Admins**
- Manage all users and agents
- Verify new agent registrations
- Monitor platform statistics
- Track overall revenue
- Block/unblock users and agents

---

## 🔑 Key Functionalities

### Authentication Flow
```
User Registration → Email Verification → Login → Dashboard
Agent Registration → Admin Verification → Login → Agent Dashboard
Google OAuth → Auto Registration → Login → User Dashboard
```

### Booking Process
```
Browse Packages → View Details → Select Package → Payment → Booking Confirmation
```

### Password Recovery
```
Enter Email → Receive OTP → Verify OTP → Reset Password → Success
```

### Real-time Chat
- Socket.IO integration for instant messaging
- Community-based chat rooms
- User presence indicators
- Message history

---

## ⚙️ Environment Configuration

The application uses the following configuration:

- **API Base URL**: Configured in `src/config.ts`
- **Socket Connection**: WebSocket URL for real-time features
- **Stripe Keys**: Public key for payment processing
- **Google OAuth**: Client ID for social authentication

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Support

For support and queries:
- Create an issue in the repository
- Contact the development team

---

## 📄 License

This project is private and proprietary.

---

## 🙏 Acknowledgments

- React and TypeScript communities
- Material-UI and Tailwind CSS teams
- Stripe for payment infrastructure
- Socket.IO for real-time capabilities

---

<div align="center">

**Built with ❤️ by the Voyago Team**

</div>
