Stellar Spend Frontend
The web-based administration, merchant, customer support, and analytics platform for Stellar Spend, a WhatsApp-native financial ecosystem built on the Stellar blockchain.
Overview
The Stellar Spend Frontend provides a modern web interface for administrators, merchants, customer support teams, compliance officers, and operations teams to manage the Stellar Spend platform.
While end users primarily interact through WhatsApp, the web platform enables platform operators to:

Manage users
Monitor transactions
Review KYC submissions
Manage merchants
Monitor blockchain activity
Configure platform settings
Track analytics
Handle support requests
Monitor fraud and risk events
Features
Admin Dashboard
Manage the entire Stellar Spend ecosystem.
Capabilities:

User management
Transaction monitoring
Merchant management
Wallet administration
Asset management
Platform configuration
Transaction Monitoring
View real-time transaction activity.
Features:

Incoming transactions
Outgoing transactions
Failed transactions
Pending transactions
Blockchain confirmations
Filters:
User
Asset
Amount
Date
Status
User Management
Manage registered users.
Features:

User profiles
Wallet information
Transaction history
KYC status
Account suspension
Risk scoring
Merchant Portal
Merchants can:
View payments
Generate payment requests
Create invoices
Manage settlements
Export reports
KYC & Compliance Dashboard
Review and approve verification requests.
Supported verification types:

National ID
Passport
Driver's License
BVN Verification
NIN Verification
Customer Support Dashboard
Support agents can:
Search users
View conversations
Review transactions
Resolve disputes
Monitor support tickets
Blockchain Explorer
Internal Stellar explorer for administrators.
Features:

Wallet lookup
Asset balances
Transaction details
Smart contract activity
Soroban contract monitoring
Analytics Dashboard
Track platform performance.
Metrics:

Total users
Active users
Transaction volume
Revenue
Merchant growth
Wallet creation rate
Technology Stack
Framework
Next.js 15
Benefits:
Server Components
App Router
Server Actions
Fast rendering
Excellent SEO
npx create-next-app@latest
Language
TypeScript
Benefits:
Type safety
Better maintainability
Improved developer experience
TypeScript 5+
Styling
Tailwind CSS
Benefits:
Utility-first styling
Rapid development
Consistent design system
npm install tailwindcss
UI Components
Shadcn UI
Provides:
Accessible components
Customizable design system
Modern dashboard components
Official website:
shadcn/ui

State Management
Zustand
Used for:
Authentication state
User preferences
Global application state
npm install zustand
Data Fetching
TanStack Query
Used for:
API requests
Caching
Pagination
Mutations
npm install @tanstack/react-query
Forms
React Hook Form
Combined with:
Zod validation
npm install react-hook-form zod
Charts
Recharts
Used for:
Revenue analytics
Transaction trends
User growth metrics
npm install recharts
Tables
TanStack Table
Features:
Sorting
Filtering
Pagination
Server-side data loading
npm install @tanstack/react-table
Application Architecture
Frontend
│
├── Admin Dashboard
├── Merchant Dashboard
├── Support Dashboard
├── Compliance Dashboard
│
▼
API Layer
│
▼
NestJS Backend
│
├── User Service
├── Wallet Service
├── Transaction Service
├── Merchant Service
├── KYC Service
│
▼
Stellar Blockchain
Project Structure
stellar-spend-frontend/

src/

├── app/

│   ├── dashboard/
│   ├── users/
│   ├── transactions/
│   ├── merchants/
│   ├── wallets/
│   ├── compliance/
│   ├── support/
│   ├── analytics/
│   ├── settings/
│   └── login/

├── components/

│   ├── ui/
│   ├── charts/
│   ├── tables/
│   ├── forms/
│   ├── layouts/
│   └── shared/

├── hooks/

│   ├── useAuth.ts
│   ├── useTransactions.ts
│   ├── useWallets.ts
│   └── useUsers.ts

├── services/

│   ├── api.ts
│   ├── auth.service.ts
│   ├── user.service.ts
│   ├── transaction.service.ts
│   ├── wallet.service.ts
│   └── merchant.service.ts

├── store/

│   ├── auth.store.ts
│   └── app.store.ts

├── types/

│   ├── user.types.ts
│   ├── wallet.types.ts
│   ├── transaction.types.ts
│   └── merchant.types.ts

├── lib/

│   ├── axios.ts
│   ├── constants.ts
│   └── utils.ts

└── middleware.ts
User Roles
Super Admin
Full platform access.
Permissions:

Manage all users
Manage merchants
View all transactions
Configure system settings
Operations Admin
Permissions:
User management
Transaction monitoring
Wallet management
Compliance Officer
Permissions:
Review KYC submissions
Approve identities
Flag suspicious activities
Support Agent
Permissions:
User support
Ticket management
Transaction investigation
Merchant
Permissions:
View merchant transactions
Create invoices
Export reports
Authentication
JWT Authentication
The frontend authenticates against the backend using JWT.
Flow:

Login
│
▼
Backend Authentication
│
▼
JWT Issued
│
▼
Stored Securely
│
▼
Protected Routes
API Integration
Axios Client
import axios from "axios";

export const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
});
Environment Variables
Create a .env.local file.
NEXT_PUBLIC_APP_NAME=Stellar Spend

NEXT_PUBLIC_API_URL=http://localhost:3000/api

NEXT_PUBLIC_STELLAR_NETWORK=testnet

NEXT_PUBLIC_SUPPORT_EMAIL=support@stellarspend.com
Pages
Dashboard
Displays:
Total users
Total transactions
Revenue
Active merchants
Wallet statistics
Users
Features:
User listing
Search
Filter
View details
Suspend account
Transactions
Features:
Real-time updates
Search
Blockchain status
Export CSV
Wallets
Features:
Wallet balances
Asset holdings
Transaction history
Merchants
Features:
Merchant onboarding
Settlement tracking
Payment analytics
Compliance
Features:
KYC review queue
Verification management
Risk analysis
Support
Features:
Ticket management
Conversation review
User lookup
Design System
Colors
Primary
#000000
Secondary
#FFFFFF
Accent
#14B8A6
Inspired by the Stellar ecosystem while maintaining a modern fintech appearance.
Performance Optimization
Implemented using:
Server Components
Dynamic Imports
Route-level code splitting
React Query caching
Image optimization
Security
Protected Routes
All dashboard routes require authentication.
RBAC
Role-Based Access Control.
Supported roles:

Super Admin
Operations Admin
Compliance Officer
Support Agent
Merchant
Audit Logging
All critical actions are logged.
Examples:

User suspension
Merchant approval
KYC decisions
Transaction overrides
Development Setup
Install Dependencies
npm install
Run Development Server
npm run dev
Build Application
npm run build
Start Production Server
npm run start
Deployment
Recommended platforms:
Vercel
Netlify
AWS Amplify
Future Enhancements
Real-time blockchain monitoring
Multi-language support
Merchant POS dashboard
Advanced fraud detection
Embedded Stellar explorer
AI-powered customer support tools
Revenue forecasting
Settlement automation
Mission
The Stellar Spend Frontend provides the operational backbone for a WhatsApp-native financial platform, enabling administrators, merchants, and support teams to manage blockchain-powered financial services at scale while delivering a seamless experience to end users.
