# Meal Planning App

## Overview

This is a meal planning application that helps users manage their fridge inventory, organize recipes, generate AI-powered weekly meal plans, and create shopping lists. The app uses AI to intelligently suggest meals based on available ingredients and expiration dates, helping reduce food waste while simplifying meal planning.

**Key Features:**
- **Receipt Scanner**: Upload photos of grocery receipts to automatically extract and add items to your fridge
- **Fridge Inventory**: Track what you have on hand with quantities and expiration dates
- **Recipe Library**: Store favorite recipes with ingredients, instructions, difficulty, and prep time
- **AI Meal Planning**: Generate 7-day dinner plans optimized for your inventory and recipe collection
- **Smart Shopping Lists**: Auto-generated lists that compare your meal plan needs against current inventory
- **Grocery Delivery Links**: One-click price comparison across Instacart, DoorDash, Uber Eats, and Weee!

## Recent Changes

**November 19, 2025 - Recipe Sharing Feature**
- Added share button to all recipe cards for easy sharing via Instagram, Messages, WhatsApp, or any messaging app
- Uses Web Share API on mobile devices - opens native share sheet with all installed apps
- Desktop fallback automatically copies recipe to clipboard with formatted message
- Shared message includes recipe name, prep time, difficulty, complete ingredients list, instructions, and source URL
- Share button located in top-right corner of recipe cards next to favorite and delete buttons
- Toast notifications confirm successful sharing or clipboard copy
- Event propagation handled properly - clicking share doesn't trigger recipe details

**November 19, 2025 - Multilingual Recipe Search**
- Added AI-powered English-to-Japanese translation for recipe search
- Users can now search in English (e.g., "cabbage") and find Japanese recipes (e.g., "キャベツ")
- Translation uses OpenAI GPT-5 with food/recipe terminology specialization
- Automatic detection of Japanese characters - skips translation when input is already Japanese
- 500ms debounced API calls to prevent excessive translation requests
- Graceful fallback: search always works even if translation fails
- Backend endpoint `/api/translate` with comprehensive error handling
- Frontend searches using both original query AND translated query for maximum coverage

**November 19, 2025 - Recipe Screenshot Upload Fallback**
- Added intelligent fallback when URL extraction fails for dynamic websites
- Screenshot upload option automatically appears after URL import errors
- Users can upload **multiple screenshots** of any recipe page when URL extraction doesn't work
- Perfect for long recipes that span multiple pages or sections
- AI vision combines all images and extracts complete recipe details (name, ingredients, instructions, prep time, difficulty)
- Backend endpoint `/api/extract-recipe-screenshot` processes multiple images using GPT-5 vision
- Seamless workflow: try URL first, fallback to screenshot(s) if needed

**November 19, 2025 - Recipe URL Import**
- Added tabbed interface to Add Recipe dialog with "Manual Entry" and "Import from URL" options
- Users can now paste recipe links from any website (Cookpad, Kurashiru, Ajinomoto, etc.) to auto-extract details
- AI extracts recipe name, prep time, difficulty, ingredients list, instructions, and image URL from web pages
- Extracted data populates manual entry form for review and editing before saving
- Backend endpoint `/api/extract-recipe-url` fetches and parses recipe web pages using AI
- Inline error messages show if recipe extraction fails
- SSRF protection blocks internal/localhost URLs for security
- Note: Dynamic sites like Kurashiru may require screenshot upload fallback

**November 19, 2025 - Receipt URL Scanning**
- Added URL-based receipt scanning alongside image upload
- Users can now paste receipt links (Instacart, Amazon Fresh, etc.) to extract grocery items
- Tabbed interface in Receipt Scanner: "Upload Image" and "Paste URL" tabs
- AI processes HTML content from URLs to identify food items with quantities and expiration estimates
- Inline error messages display scan failures with clear, user-friendly feedback
- Tab state persists through scan attempts - no accidental tab switches
- Error automatically clears when user modifies URL input
- Backend endpoint `/api/scan-receipt-url` fetches and parses receipt web pages

**November 19, 2025 - Meal Planning Enhancements**
- Added servings/people count to meal plans - users can now specify how many people they're cooking for
- Implemented meal feedback system with star ratings (1-5) and portion size feedback (too small, just right, too large)
- Meals can now be marked as complete by clicking on them, showing a darker color and checkmark
- AI meal planning now considers servings count and past feedback when generating plans
- Feedback history helps AI suggest better recipes and portion sizes over time
- Added visual indicators for completed meals with muted colors and check icons

**November 18, 2025 - Japanese Recipe Source Tracking**
- Added links to popular Japanese recipe websites (Cookpad, Kurashiru, Ajinomoto) at top of Recipe Library
- Recipes now support source attribution with visual badges showing which website they're from
- Each recipe card displays a colorful source badge with icon (Cookpad=Utensils, Kurashiru=Salad, Ajinomoto=Soup)
- External link buttons on recipes open original source URLs in new tabs
- Users can select recipe source when adding new recipes to their library

**November 18, 2025 - Receipt Scanner Feature**
- Added AI-powered receipt scanning to automatically extract grocery items from photos
- Users can upload receipt images and AI vision extracts item names, quantities, and expiration estimates
- Intelligent validation ensures only valid food items are added to the fridge
- 10MB JSON payload limit for handling large receipt images
- Proper error handling with user-friendly messages and status codes

**November 18, 2025 - Modern Design Overhaul**
- Implemented trendy, vibrant purple-to-cyan gradient color scheme throughout the app
- Switched to Plus Jakarta Sans font for a modern, contemporary feel
- Enhanced all components with rounded-3xl cards, soft shadows, and smooth hover transitions
- Made grocery delivery service links highly prominent with gradient buttons (Instacart, DoorDash, Uber Eats, Weee!)
- Updated all UI elements to follow Linear/Notion-inspired design patterns
- Replaced all emojis with Lucide React icons for consistency
- Ensured all buttons use proper size props without manual dimension overrides

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build Tools**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server for fast hot module replacement
- Wouter for lightweight client-side routing (single-page application)

**UI Component System**
- shadcn/ui components built on Radix UI primitives for accessible, customizable components
- Tailwind CSS for utility-first styling with custom design tokens
- Class Variance Authority (CVA) for variant-based component styling
- Design philosophy follows productivity app patterns (Notion, Asana, Linear) emphasizing clarity over visual flourish

**State Management & Data Fetching**
- TanStack Query (React Query) for server state management, caching, and API synchronization
- Form handling with React Hook Form and Zod for validation
- No global client state - relies on server state and local component state

**Component Structure**
- Main application container with tab-based navigation (Fridge, Recipes, Meal Plan, Shopping List)
- Reusable UI components in `/components/ui` following shadcn conventions
- Feature components in `/components` (FridgeInventory, RecipeLibrary, MealPlanWeek, ShoppingList)
- Dialog-based forms for adding ingredients and recipes

### Backend Architecture

**Server Framework**
- Express.js with TypeScript for the REST API
- ESM (ES Modules) throughout the codebase for modern JavaScript module system
- Custom middleware for request logging and JSON parsing
- Vite middleware integration for development with HMR

**API Design**
- RESTful endpoints organized by resource type:
  - `/api/ingredients` - CRUD operations for fridge inventory
  - `/api/recipes` - CRUD operations for recipe management
  - `/api/meal-plans` - Meal plan generation and retrieval
  - `/api/shopping-items` - Shopping list management
  - `/api/extract-recipe-url` - AI-powered recipe extraction from URLs
  - `/api/extract-recipe-screenshot` - AI vision-based recipe extraction from screenshots
  - `/api/scan-receipt-url` - AI-powered receipt scanning from URLs
  - `/api/scan-receipt` - AI vision-based receipt scanning from images
- Request validation using Zod schemas from shared schema definitions
- Error handling with appropriate HTTP status codes

**Business Logic**
- Storage layer abstraction (`IStorage` interface) for database operations
- Separation of concerns: routes handle HTTP, storage handles data access
- AI service integration for meal plan generation using OpenAI-compatible API

### Data Storage Solutions

**Database**
- PostgreSQL as the primary database (via Neon serverless)
- Drizzle ORM for type-safe database queries and migrations
- Schema-first approach with TypeScript types derived from Drizzle schemas

**Schema Design**
- `ingredients` table: tracks fridge inventory with name, quantity, expiration info
- `recipes` table: stores recipe details including ingredients array, instructions array, difficulty, prep time, and optional images
- `meal_plans` table: stores weekly meal plans with JSON-serialized plan data
- `shopping_items` table: manages shopping list items linked to meal plans
- UUID primary keys for all tables
- Arrays stored as native PostgreSQL array types for ingredients and instructions

**Data Flow**
- Shared schema definitions in `/shared/schema.ts` used by both frontend and backend
- Zod schemas for runtime validation of incoming data
- Type inference ensures frontend and backend stay synchronized

### External Dependencies

**AI Integration**
- OpenAI API (via Replit AI Integrations service) for intelligent meal plan generation
- Custom prompt engineering to consider inventory, recipe difficulty, and expiration dates
- JSON-formatted responses parsed into meal plan structure

**Database Service**
- Neon Serverless Postgres for managed database hosting
- Connection pooling handled by `@neondatabase/serverless` driver
- Environment variable `DATABASE_URL` for connection configuration

**UI Component Libraries**
- Radix UI primitives for 20+ accessible component foundations (Dialog, Popover, Tabs, etc.)
- Lucide React for consistent icon system
- date-fns for date manipulation and formatting
- embla-carousel-react for carousel functionality

**Development Tools**
- Replit-specific plugins for development banner, runtime error overlay, and cartographer
- tsx for TypeScript execution in development
- esbuild for production builds
- drizzle-kit for database migrations

**Design System**
- Google Fonts (Plus Jakarta Sans) for modern, slightly rounded typography
- **Modern gradient color scheme**: Vibrant purple (#8B5CF6) to cyan (#06B6D4) gradients
- Custom CSS variables for theming with light/dark mode support
- **Contemporary styling**: rounded-3xl cards, soft shadows, smooth hover transitions
- **Prominent grocery delivery links**: Gradient buttons in shopping list for Instacart, DoorDash, Uber Eats, and Weee!
- Tailwind CSS with custom configuration for consistent spacing, colors, and border radius
- Design guidelines documented in `design_guidelines.md` for productivity-focused UI patterns inspired by Linear and Notion

### Authentication & Authorization

Currently, the application does not implement user authentication. All data is accessible without login, suggesting this is either a single-user application or authentication is planned for future implementation.