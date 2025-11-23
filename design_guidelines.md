# Modern Meal Planning App Design Guidelines

## Design Approach

**Selected Approach:** Reference-Based (Modern Productivity Tools)

Drawing inspiration from Linear's clean minimalism, Notion's card-based organization, and Raycast's delightful micro-interactions. The design prioritizes efficient workflows while incorporating contemporary visual treatments that make daily meal planning enjoyable.

**Core Principles:**
- Contemporary aesthetics meet functional clarity
- Generous whitespace and breathing room
- Smooth, purposeful micro-interactions
- Vibrant accent gradients for key actions
- Card-based architecture with depth and dimension

## Typography

**Font Stack:**
- Primary: Plus Jakarta Sans (Google Fonts) - modern, slightly rounded for warmth
- Fallback: Inter

**Hierarchy:**
- App Title: text-2xl font-bold tracking-tight
- Page Headers: text-3xl font-bold
- Section Headers: text-xl font-semibold
- Card Titles: text-lg font-semibold
- Body: text-base font-medium (increased weight for better readability)
- Labels: text-sm font-medium
- Meta/Captions: text-xs font-medium

## Layout System

**Spacing Primitives:** Tailwind units of 3, 4, 6, 8, 12, 16
- Generous component padding: p-6 or p-8
- Card spacing: gap-6 or gap-8
- Section margins: mb-12 or mb-16
- Button padding: px-6 py-3 or px-8 py-4

**Container Strategy:**
- Main app: max-w-7xl mx-auto px-6 lg:px-8
- Content sections: max-w-6xl mx-auto
- Form containers: max-w-2xl mx-auto

## Component Library

**Navigation:**
- Floating top bar with glassmorphism effect (backdrop-blur-lg with subtle transparency)
- Height: h-20
- Rounded corners: rounded-full on desktop, full-width on mobile
- Tab pills with active state using gradient backgrounds and rounded-full
- Position: sticky top-4 with mx-4 for floating effect

**Cards (Universal Pattern):**
- Base: rounded-2xl with soft shadow (shadow-lg shadow-black/5)
- Padding: p-6 or p-8
- Hover state: subtle lift (transform translate-y-[-2px]) with increased shadow
- Border: 1px subtle border for definition
- Background: solid with optional gradient overlay for CTAs

**Fridge Inventory:**
- Masonry-style grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
- Search bar: rounded-full with leading icon, backdrop-blur effect
- Ingredient cards: compact height, horizontal layout (image left, details right)
- Expiration indicator: pill badge with gradient for "expiring soon"
- Quick-add FAB: fixed bottom-right, rounded-full, large (w-16 h-16), gradient background

**Recipe Library:**
- Grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8
- Recipe cards: vertical layout, generous padding
- Image: aspect-[4/3] rounded-xl, object-cover with subtle overlay gradient
- Badge cluster: flex gap-2, rounded-full pills for time/difficulty
- Hover: image slight zoom (scale-105), smooth transition
- "Create Recipe" card: dashed border with gradient icon, centered content

**Weekly Meal Plan:**
- Horizontal scroll on mobile, full seven-day grid on desktop
- Day cards: rounded-2xl p-8, equal height
- Date header: large, bold with gradient text effect
- Meal slots: rounded-xl nested cards with dashed border for empty states
- Drag-drop indicators: gradient border pulse animation on hover
- "Generate Plan" CTA: full-width gradient button with icon, rounded-xl, py-4

**Shopping List:**
- Sticky category headers: backdrop-blur with gradient underline
- Checkbox items: large touch targets (min-h-12), rounded-lg hover backgrounds
- Grouped sections: mb-8 spacing between categories
- Smart grouping badges: gradient backgrounds
- "Share List" button: gradient outline variant

**Forms & Inputs:**
- Text inputs: rounded-xl border-2 px-6 py-4, generous height
- Focus state: gradient border animation
- Floating labels: animated label transition on focus
- Select dropdowns: custom styled with gradient caret
- Date/time pickers: modern calendar UI with gradient accents

**Buttons:**
- Primary: rounded-xl px-8 py-4 font-semibold, gradient background
- Secondary: rounded-xl px-8 py-4 font-semibold, gradient border with transparent bg
- Ghost: rounded-xl px-6 py-3, hover shows gradient background
- Icon buttons: rounded-full p-3, hover gradient background
- All buttons: smooth transitions (300ms), subtle scale on press

**Modals & Overlays:**
- Backdrop: blur effect (backdrop-blur-md)
- Modal container: rounded-3xl max-w-2xl with dramatic shadow
- Slide-up animation on mobile, fade + scale on desktop
- Close button: top-right, rounded-full with gradient hover

**Empty States:**
- Centered layout with generous padding (py-16)
- Large gradient icon (w-24 h-24)
- Title + description with CTA button below
- Subtle background gradient circle behind icon

## Animations

**Purposeful Micro-Interactions:**
- Card hover: transform translate-y-[-4px] + shadow increase (150ms ease-out)
- Button press: scale-95 (100ms)
- Page transitions: fade + slight slide (300ms)
- Checkbox toggle: checkmark draw animation (200ms)
- Modal entry: backdrop fade (200ms) + content scale + slide (300ms staggered)
- Gradient shimmer on loading states
- Drag preview: slight rotation + shadow (transform rotate-2)

**Interaction Feedback:**
- Success actions: subtle confetti or checkmark bounce
- Item additions: slide-in from bottom with spring animation
- Deletions: slide-out + fade (200ms)
- List reordering: smooth position transitions

## Icons

**Library:** Heroicons (outline for default, solid for active states)
**Sizing:**
- Inline text: w-4 h-4
- Buttons: w-5 h-5
- Cards/headers: w-6 h-6
- Empty states: w-16 h-16 or w-24 h-24
- Navigation: w-6 h-6

## Images

**Recipe Cards:**
- High-quality food photography, 800x600px minimum
- Position: top of card, rounded-xl, object-cover
- Gradient overlay on bottom third for text legibility
- Empty state: gradient background with centered utensils icon

**No Hero Section:** Utility-focused app launches directly into main interface with floating navigation bar.