# PORTFOLIX AI - Enterprise UI Wireframes

## 🎯 Executive Summary
Enterprise-grade AI-powered portfolio builder with dynamic section architecture, LinkedIn integration, and multiple data import methods.

## 📋 UI Wireframe Components

### 1. Landing Page Architecture

#### 1.1 Hero Section
- **3D Canvas Background**: Particle system with floating text
- **Primary CTA**: "Build Your Portfolio" button
- **Secondary CTA**: "Watch Demo" link
- **Navigation Bar**: Logo, Features, Templates, Pricing, Login/Sign Up
- **Mobile**: Hamburger menu with slide-out navigation

#### 1.2 Features Grid
- **Grid Layout**: 2x2 desktop, 1x4 mobile
- **Feature Cards**: 
  - AI-Powered Builder
  - LinkedIn Integration
  - Dynamic Templates
  - Real-time Analytics
- **Interactive Hover**: 3D tilt effects with glow

#### 1.3 Template Preview Carousel
- **Auto-scrolling**: Horizontal infinite scroll
- **Template Cards**: 16:9 aspect ratio with preview images
- **Hover States**: Zoom + overlay with template name
- **Navigation**: Arrow controls + dot indicators

#### 1.4 Pricing Tiers
- **Card Layout**: Pro/Plus comparison
- **Feature Lists**: Checkmarks with key features
- **CTA Buttons**: "Start Free Trial" / "Get Started"
- **Toggle**: Monthly/Annual billing switch

### 2. Authentication System

#### 2.1 Registration Modal
- **Step 1**: Email/Phone input with validation
- **Step 2**: OTP input (auto-submit on 6th digit)
- **Alternative Options**: Google OAuth, LinkedIn OAuth, Magic Link
- **Progress Indicator**: Step-by-step visual progress

#### 2.2 Login Interface
- **Email/Password**: Standard form with validation
- **Social Login**: Google/LinkedIn buttons
- **Magic Link**: Email-only option
- **Forgot Password**: Reset flow integration

### 3. Dashboard Interface

#### 3.1 Sidebar Navigation
- **Collapsible**: Desktop expandable/collapsible
- **Menu Items**: 
  - Dashboard
  - My Portfolios
  - Templates
  - Analytics
  - Settings
  - Help
- **User Profile**: Avatar + name + dropdown
- **Mobile**: Bottom tab bar navigation

#### 3.2 Dashboard Content
- **Stat Cards**: Views, Visitors, Contacts, Avg Time
- **Activity Feed**: Real-time updates with timestamps
- **Quick Actions**: Create Portfolio, Import Data, View Analytics
- **Recent Portfolios**: Grid of portfolio thumbnails

### 4. Portfolio Builder Wizard

#### 4.1 Template Selection (Step 1)
- **Template Grid**: 3-4 columns desktop, 1-2 mobile
- **Filter Bar**: Category, Color, Industry, Section Count
- **Search**: Fuzzy matching with instant results
- **Preview Modal**: Full-screen template preview
- **Selection**: Click to select with visual feedback

#### 4.2 Data Import (Step 2)
- **Import Options**: LinkedIn, Resume Upload, Manual Entry, GitHub
- **LinkedIn OAuth**: Connect button with permission scope
- **Resume Upload**: Drag-drop zone with file validation
- **Progress Indicator**: Upload/processing status

#### 4.3 Dynamic Form Builder (Step 3)
- **Template-Driven**: Sections based on template requirements
- **Smart Forms**: Auto-populate from imported data
- **Section Management**: Add/remove/reorder sections
- **Real-time Preview**: Live preview side panel
- **Validation**: Real-time field validation

#### 4.4 Customization (Step 4)
- **Theme Selector**: Color schemes, fonts, layouts
- **Content Editor**: Rich text editor for descriptions
- **Media Upload**: Image/video upload with optimization
- **SEO Settings**: Meta tags, descriptions, keywords

### 5. Template Library

#### 5.1 Browse Interface
- **Filter Sidebar**: Category, style, industry, sections
- **Search Bar**: Instant search with filters
- **Sort Options**: Popular, newest, rating, sections
- **Grid View**: Template cards with hover previews
- **List View**: Detailed list with descriptions

#### 5.2 Template Details
- **Full Preview**: Live template preview
- **Requirements**: Section count, features needed
- **Customization Options**: Available modifications
- **Usage Stats**: Views, downloads, ratings

### 6. Generated Portfolio Sites

#### 6.1 Portfolio Display
- **Responsive Design**: Mobile-first approach
- **Navigation**: Smooth scrolling between sections
- **Contact Form**: Integrated with reCAPTCHA
- **Analytics Beacon**: Invisible tracking pixel
- **PWA Features**: Install prompt, offline capability

#### 6.2 Admin Controls
- **Edit Mode**: Toggle for live editing
- **Analytics Dashboard**: Embedded analytics view
- **Share Options**: Social media, direct link, QR code
- **Export**: PDF download, print optimization

### 7. Super-Admin Dashboard

#### 7.1 Global KPIs
- **Revenue Charts**: Monthly/weekly/daily views
- **User Metrics**: Sign-ups, active users, churn
- **System Health**: API status, database performance
- **Alert Panel**: Critical issues and warnings

#### 7.2 User Management
- **User Table**: Searchable, filterable user list
- **Actions**: Impersonate, edit credits, force upgrade
- **Activity Logs**: User action tracking
- **Segmentation**: User grouping and targeting

#### 7.3 Template Management
- **Upload Interface**: Template submission form
- **Validation**: Automated template validation
- **Performance Metrics**: Usage analytics per template
- **A/B Testing**: Template variant management

## 🎨 Design System

### Color Palette
- **Primary**: Deep charcoal (#1a1a1a)
- **Secondary**: Warm gray (#6b7280)
- **Accent**: Electric blue (#3b82f6)
- **Success**: Emerald (#10b981)
- **Warning**: Amber (#f59e0b)
- **Error**: Rose (#f43f5e)

### Typography
- **Display**: Canela (serif) for headings
- **Body**: Suisse Int'l (sans-serif) for content
- **Mono**: JetBrains Mono for code

### Spacing System
- **Base Unit**: 4px
- **Scale**: 4, 8, 12, 16, 24, 32, 48, 64, 96px

### Component Library
- **Buttons**: Primary, secondary, ghost, danger variants
- **Forms**: Input, textarea, select, checkbox, radio
- **Cards**: Standard, elevated, outlined styles
- **Modals**: Centered, full-screen, drawer variants
- **Navigation**: Tabs, breadcrumbs, pagination

## 📱 Responsive Breakpoints
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px - 1440px
- **Large**: 1440px+