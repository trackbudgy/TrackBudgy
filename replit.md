# Finance Tracker Application

## Overview

This is a comprehensive personal finance tracking application built as a full-stack web solution with user authentication. The system provides an Excel-like interface for managing monthly income and expenses with advanced categorization, filtering, and reporting capabilities. It features a React-based frontend with shadcn/ui components, an Express.js backend with Replit authentication, and PostgreSQL database integration using Drizzle ORM. Each user has their own personalized data and settings.

## User Preferences

- Preferred communication style: Simple, everyday language
- Interface language: Turkish (all GUI elements)
- New features requested: Investment goal tracking and monitoring
- UI improvement: Sign-up button should be visible without scrolling on main page

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript, using Vite for build tooling
- **UI Library**: shadcn/ui components built on Radix UI primitives with Tailwind CSS styling
- **State Management**: TanStack Query (React Query) for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Forms**: React Hook Form with Zod validation for type-safe form handling

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Authentication**: Replit OpenID Connect integration with Passport.js
- **API Design**: RESTful API with structured route handling and protected endpoints
- **Storage**: PostgreSQL database with Drizzle ORM for type-safe operations
- **Session Management**: PostgreSQL session store with connect-pg-simple
- **Validation**: Zod schemas for runtime type validation and API contract enforcement

### Data Storage Solutions
- **ORM**: Drizzle ORM for type-safe database operations
- **Database**: PostgreSQL configured for production deployment with user authentication
- **Schema**: User-isolated tables for records, categories, accounts, and templates with proper relationships
- **Session Storage**: PostgreSQL-backed session management for authentication
- **User Data**: All financial data is user-specific and isolated per authenticated user
- **Migrations**: Drizzle Kit for database schema management and versioning

### Core Data Models
- **Users**: Authentication profiles with email, name, and profile information from Replit
- **Records**: Financial transactions with date, amount, category, account, and type classification (user-specific)
- **Categories**: Hierarchical categorization system with subcategories for income and expense types (user-specific)
- **Accounts**: Payment method tracking (cards, cash, bank transfers) (user-specific)
- **Templates**: Monthly entry templates with pre-configured categories and defaults (user-specific)

### Application Structure
- **Authentication Flow**: Landing page for logged-out users, protected dashboard for authenticated users
- **Multi-Sheet Interface**: Mimics Excel workbook structure with Records, Panel, Summary, and Settings sheets
- **Month/Year Filtering**: Dynamic filtering system for time-based data analysis
- **Template System**: User-specific pre-populated category templates for quick monthly data entry
- **Real-time Updates**: Live data synchronization across all interface sections
- **User Management**: Profile display, logout functionality, and personalized experience

### Development Workflow
- **Hot Reload**: Vite development server with HMR for rapid development
- **Type Safety**: End-to-end TypeScript with shared schema definitions
- **Build Process**: Separate client and server build pipelines with production optimization
- **Path Aliases**: Configured import aliases for clean module resolution

## Recent Changes (January 2025)

### User Authentication Implementation
- **Date**: January 2025
- **Changes**: Implemented full user authentication system using Replit's OpenID Connect
- **Architecture**: Added user isolation for all financial data, protected API endpoints
- **Database**: Updated schema to include user relationships for all data models
- **Frontend**: Added landing page, authentication routing, and user profile display
- **Seeding**: Automatic default categories and accounts creation for new users

### Turkish Language Interface & Investment Tracking
- **Date**: January 2025
- **Changes**: Converted entire GUI to Turkish language and added investment goal tracking
- **Features**: Investment goals with progress tracking, investment transactions, goal categories
- **UI Improvements**: Sign-up button now visible without scrolling on landing page
- **Localization**: All interface elements, navigation, forms, and messages in Turkish
- **Database**: Added investment_goals and investment_transactions tables with full CRUD operations

### Account Types & Data Localization
- **Date**: January 2025
- **Changes**: Added new account types (Borsa, Değerli Maden) and completed Turkish localization
- **New Account Types**: Stock market (Borsa) and precious metals (Değerli Maden) account types with appropriate icons
- **Data Migration**: Updated existing English category names and subcategories to Turkish in database
- **Localization**: Converted all existing user data (categories, subcategories, account names) from English to Turkish
- **Template System**: Fixed template creation functionality to work with Turkish categories

### Drag-and-Drop Category Reordering
- **Date**: August 5, 2025
- **Changes**: Successfully implemented drag-and-drop category reordering functionality
- **Features**: Users can drag categories by grip icon to reorder within same type (income/expense)
- **Technical Implementation**: HTML5 drag-and-drop API with visual feedback and real-time updates
- **Database**: Added sortOrder column to categories table with API endpoint for reordering
- **UI/UX**: Visual feedback with opacity changes, blue borders, and hover effects during drag operations
- **Backend**: `/api/categories/update-order` endpoint using raw PostgreSQL queries to bypass Drizzle ORM issues
- **Resolution**: Fixed "No values to set" error by implementing direct database pool connection instead of ORM
- **Status**: Fully functional and tested

### Comprehensive BIST Stock Price System
- **Date**: August 5, 2025
- **Changes**: Expanded from 28 stocks to full BIST coverage with intelligent auto-discovery
- **Architecture**: Dynamic symbol discovery system using yfinance and pattern matching
- **Stock Coverage**: 400+ BIST stocks including all major sectors (banking, tech, retail, energy, etc.)
- **Auto-Discovery**: BistSymbolFetcher class dynamically discovers all available Turkish stocks
- **Real-time Updates**: Yahoo Finance integration with .IS suffix for all BIST symbols
- **Smart Scheduling**: Market-aware updates (5min during trading hours, 30min off-hours)
- **Database Integration**: Automatic BIST stock database population and updates
- **API Endpoints**: Full CRUD operations for stocks, prices, and database management
- **User Interface**: "Tüm Fiyatları Yenile" button for manual refresh of all stocks
- **Performance**: Batch processing with rate limiting to respect API limits
- **Status**: Production-ready comprehensive BIST stock tracking system

### Cost Optimization Implementation
- **Date**: August 8, 2025
- **Critical Issue**: Budget constraints requiring immediate cost reduction measures
- **Major Changes**: 
  - Reduced update frequency from 5 minutes to 30 minutes (83% reduction in API calls)
  - Implemented portfolio-only price updates (95%+ reduction in API calls - from 500+ stocks to user's 5-10 stocks)
  - Created dual update system: portfolio-only for efficiency, full update for manual refresh
- **Technical Implementation**: 
  - New `updatePortfolioStockPrices()` function in StockPriceService
  - `getActivePortfolioStockIds()` method in storage to get only stocks users own
  - Modified scheduler to use portfolio-only updates by default
- **User Interface**: Updated button text and added cost optimization explanations
- **Documentation**: Created MALIYET_OPTIMIZASYONU.md with cost-saving strategies
- **Cost Impact**: Reduced API calls from ~144,000/day to ~15-30/day (99.98% reduction)
- **Ultra Optimization**: Only 3 daily updates at optimal times (11:00, 14:00, 17:00)
- **Status**: Ultra cost optimization successfully implemented and active

### Dynamic Account Management System
- **Date**: August 5, 2025
- **Changes**: Implemented intelligent account creation form with type-specific fields
- **User Experience**: Step-by-step account creation starting with type selection
- **Account Types**: Bank accounts, credit cards, cash, stock accounts, precious metals
- **Smart Forms**: Dynamic form fields based on selected account type
- **Credit Cards**: Special fields for credit limit and available credit tracking
- **Stock Accounts**: Broker information and account number fields
- **Balance Management**: Inline editing of account balances with currency support
- **Validation**: Type-specific validation and helpful placeholder text
- **Database**: Extended accounts table with balance and currency fields
- **API**: PATCH endpoint for account balance updates
- **Status**: Production-ready with user-friendly interface

## External Dependencies

### Authentication & Security
- **Replit Auth**: OpenID Connect integration via `openid-client` and `passport`
- **Session Management**: Secure session handling with `express-session` and PostgreSQL storage
- **Middleware**: Authentication middleware protecting all finance-related endpoints

### Database Integration
- **Neon Database**: Serverless PostgreSQL provider via `@neondatabase/serverless`
- **Connection**: Environment variable-based database URL configuration
- **Session Management**: PostgreSQL session store with `connect-pg-simple`

### UI Component Libraries
- **Radix UI**: Comprehensive set of accessible, unstyled UI primitives
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Lucide React**: Icon library providing consistent iconography
- **Embla Carousel**: Touch-friendly carousel component for data presentation

### Form and Validation
- **React Hook Form**: Performant form library with minimal re-renders
- **Zod**: Runtime schema validation with TypeScript integration
- **Date-fns**: Date manipulation and formatting utilities

### Development Tools
- **Replit Integration**: Platform-specific plugins for development environment
- **ESBuild**: Fast JavaScript bundler for server-side code
- **PostCSS**: CSS processing with Tailwind CSS and Autoprefixer