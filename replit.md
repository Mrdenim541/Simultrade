# P2P Trader Pro

## Overview

P2P Trader Pro is a mobile-first cryptocurrency trading application that provides real-time monitoring of P2P markets and simulated leveraged trading. The application is built as a Progressive Web App (PWA) with a Binance-inspired dark theme interface, focusing on cryptocurrency trading simulation, P2P market monitoring, and custom price alerts.

The system enables users to track cryptocurrency spreads, simulate leveraged trading positions (2x, 5x, 10x, 20x), monitor P2P offers, and receive alerts based on market conditions. It's designed primarily for educational and simulation purposes rather than actual trading.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **UI Framework**: Radix UI components with shadcn/ui styling system
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Mobile-First Design**: Responsive layout optimized for mobile devices with bottom navigation

### Backend Architecture
- **Runtime**: Node.js with Express server
- **Language**: TypeScript with ES modules
- **Real-time Communication**: WebSocket server for live market data updates
- **Data Storage**: In-memory storage with interfaces designed for easy database migration
- **API Design**: RESTful endpoints for CRUD operations with WebSocket for real-time features

### Component Structure
- **Page-based Architecture**: Separate pages for Home, P2P, Trading, Alerts, and Stats
- **Reusable Components**: Modular UI components including trading charts, position cards, and navigation
- **Custom Hooks**: Centralized trading logic and WebSocket connection management
- **Type Safety**: Comprehensive TypeScript interfaces for all data structures

### Trading Simulation System
- **Price Generation**: Custom trading simulator that generates realistic candlestick data
- **Position Management**: Support for long/short positions with configurable leverage
- **P&L Calculation**: Real-time profit/loss calculations based on entry and current prices
- **Market Data**: Simulated market data for multiple trading pairs (BTC/USDT, ETH/USDT, BNB/USDT)

### Real-time Features
- **WebSocket Integration**: Live price updates and market data streaming
- **Alert System**: Configurable price alerts with multiple trigger types
- **Portfolio Tracking**: Real-time portfolio balance and performance metrics
- **P2P Monitoring**: Live monitoring of buy/sell offers with spread calculations

## External Dependencies

### Core Framework Dependencies
- **React & React DOM**: Frontend framework for building the user interface
- **TypeScript**: Type safety and enhanced development experience
- **Vite**: Modern build tool and development server
- **Express**: Web application framework for the backend server

### UI and Styling
- **Radix UI**: Comprehensive component library for accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Icon library for consistent iconography
- **Class Variance Authority**: Utility for managing conditional CSS classes

### State Management and Data Fetching
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation for type-safe data handling

### Development and Database
- **Drizzle ORM**: TypeScript ORM with schema definition
- **PostgreSQL**: Database system (configured via Drizzle but can be adapted)
- **WebSocket (ws)**: Real-time bidirectional communication

### Build and Development Tools
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS & Autoprefixer**: CSS processing and vendor prefixing
- **TSX**: TypeScript execution for development server

### Specialized Libraries
- **Date-fns**: Date manipulation and formatting
- **Wouter**: Lightweight routing for single-page applications
- **Embla Carousel**: Touch-friendly carousel component

The application is designed to be easily deployable on platforms like Replit with minimal configuration, using environment variables for database connections and supporting both development and production environments.