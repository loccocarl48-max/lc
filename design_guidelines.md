# Design Guidelines: Surprising Gift Service

## Design Approach

**Selected Approach:** Reference-Based with Custom Interactive Elements

**Primary References:** 
- Instagram's visual card system for gift previews
- Etsy's playful, gift-oriented aesthetic
- Interactive game-like UI patterns for reveal animations

**Core Principles:**
- Playful and joyful visual language that evokes excitement
- Clear, intuitive creation flow that feels effortless
- Interactive delight through tactile animations
- Warm, inviting atmosphere that encourages sharing

## Typography

**Font Families:**
- Primary Headings: Courgette (cursive, playful) via Google Fonts
- Body & UI: Roboto Slab (warm, readable serif) via Google Fonts

**Type Scale:**
- Hero Headline: text-5xl to text-7xl (Courgette)
- Section Headers: text-3xl to text-4xl (Courgette)
- Card Titles: text-xl to text-2xl (Roboto Slab, semi-bold)
- Body Text: text-base to text-lg (Roboto Slab)
- UI Labels: text-sm (Roboto Slab, medium weight)
- Micro Copy: text-xs (Roboto Slab)

## Layout System

**Spacing Primitives:**
Primary spacing units: 2, 4, 6, 8, 12, 16, 24
- Tight spacing: p-2, gap-4
- Standard spacing: p-6, gap-8, mb-12
- Generous spacing: py-16, py-24 for sections
- Extra generous: py-32 for hero

**Container Strategy:**
- Full-width hero: w-full with max-w-7xl inner content
- Content sections: max-w-6xl mx-auto
- Card grids: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Form containers: max-w-2xl

## Component Library

### Navigation
**Header:**
- Fixed/sticky navigation with logo (Courgette wordmark)
- Primary CTA button: "Create Gift" (prominent, rounded-full)
- Secondary links: Login, Feed, Help
- Mobile: Hamburger menu with slide-in drawer

### Hero Section
**Layout:**
- Two-column split on desktop (60/40)
- Left: Headline + subheading + dual CTAs
- Right: Animated gift box preview or rotating gift samples
- Full-width on mobile with stacked content
- Background: Subtle gradient or soft pattern

**Content:**
- Headline: "Send Joy, Surprise Someone Special" (text-6xl, Courgette)
- Subheading: Explains the service in 1-2 sentences
- Primary CTA: "Create Your First Gift" (large, prominent)
- Secondary CTA: "See How It Works" (outline style)

### Gift Creation Interface
**Multi-Step Form:**
- Progress indicator at top (step 1/4 style)
- Step 1: Choose occasion template (grid of 6-8 cards)
- Step 2: Upload photo or select from library (drag-drop zone)
- Step 3: Write message (large textarea with character count)
- Step 4: Select reveal animation (preview thumbnails)
- Navigation: Back/Next buttons, floating action button for "Create Gift"

**Template Cards:**
- Rounded-2xl cards with icon, title, subtle hover lift
- Grid layout: 2 columns mobile, 3-4 desktop
- Each card shows preview of occasion theme

### Reveal Animation Showcase
**Section Layout:**
- Grid of interactive preview cards (3 columns desktop, 2 tablet, 1 mobile)
- Each card demonstrates one reveal type
- Hover or tap triggers mini animation preview

**Animation Types:**
- Gift Box (classic unwrapping)
- Bubble Wrap (pop bubbles to reveal)
- Scratch Card (scratch-off surface)
- Surprise Egg (crack the egg)
- Love Letter (envelope opening)
- Confetti Burst (celebration reveal)

Each card includes:
- Animated thumbnail/GIF
- Animation name (text-xl, Courgette)
- Brief description
- "Try It" button

### Gift Preview/Share Page
**Layout:**
- Centered, immersive full-viewport experience
- Interactive reveal element takes center stage
- Gift message displays after reveal
- Share buttons at bottom (subtle, don't distract)

**Reveal Interaction:**
- Large canvas/container (max 600px width)
- Touch/click responsive
- Completion celebration (confetti, sparkles)
- Smooth transition to message display

### Features Section
**Three-Column Grid:**
- Column 1: "Create in Minutes" - Fast, intuitive creation flow
- Column 2: "Multiple Reveal Styles" - Choose your surprise
- Column 3: "Share Anywhere" - Link-based sharing

Each feature:
- Icon at top (custom illustrated icons)
- Feature title (text-2xl, Courgette)
- Description paragraph
- Card style: rounded-xl with subtle shadow

### Occasions/Templates Section
**Horizontal Scroll Gallery:**
- Shows 8-10 occasion types
- Large, visually rich cards with sample gift preview
- Each card: 300-400px wide, rounded-xl
- Smooth scroll with navigation arrows
- Categories: Birthday, Valentine, Anniversary, Thank You, Congratulations, Get Well, Holiday, Just Because

### Social Proof Section
**Layout:**
- Centered statistics in 3-column grid
- "10,000+ Gifts Sent Daily"
- "Used in 150+ Countries"
- "4.8★ User Rating"
- Large numbers (text-4xl) with labels below

### Footer
**Multi-Column Layout (4 columns desktop, stacked mobile):**
- Column 1: Logo, tagline, social icons
- Column 2: Product links (Create, Feed, Templates)
- Column 3: Support (Help, FAQ, Contact)
- Column 4: Legal (Privacy, Terms)
- Newsletter signup: Email input + Subscribe button
- Bottom bar: Copyright, language selector

## Visual Enhancements

### Cards & Containers
- Rounded corners: rounded-xl to rounded-2xl
- Subtle shadows: shadow-sm to shadow-lg on hover
- Border treatment: Fine 1px borders with soft opacity
- Hover states: Subtle lift (translate-y) and shadow increase

### Buttons
**Primary CTA:**
- Large, rounded-full style
- Bold text (font-semibold)
- Generous padding (px-8 py-4)
- When on images: backdrop-blur-md with semi-transparent background

**Secondary Buttons:**
- Outline style or ghost style
- Same size as primary for balance
- Rounded-xl

### Input Fields
**Text Inputs:**
- Rounded-lg borders
- Clear focus states with ring
- Placeholder text with reduced opacity
- Large touch targets (min h-12)

**Textareas:**
- For gift messages: Large, comfortable size (min-h-48)
- Character counter in corner
- Rounded-xl

### Interactive Elements
**Drag & Drop Zone:**
- Dashed border when empty
- Solid border on hover
- Large icon and helper text
- Preview thumbnail after upload

## Images

**Hero Image:**
- Large, joyful image showing someone receiving/opening a gift
- Position: Right side of hero split
- Alternative: Animated illustration of various gift boxes floating/rotating
- Size: Approximately 600x600px, contained within hero column

**Occasion Template Previews:**
- Each template card includes sample gift visualization
- Show themed elements (balloons for birthday, hearts for valentine, etc.)
- Size: 300x200px per card
- Style: Colorful, illustrative

**Feature Icons:**
- Custom illustrated icons for each feature
- Playful, rounded style matching Courgette font personality
- Size: 80x80px
- Placement: Centered above feature title

**Gift Preview Samples:**
- Throughout landing page, show examples of completed gifts
- Carousel or grid of real user gifts (anonymized)
- Demonstrate different reveal animations in action
- Size: Varied, 400-600px width

**Background Elements:**
- Hero: Soft gradient or subtle pattern (confetti, stars, hearts)
- Sections: Alternating subtle background treatments for visual rhythm
- No heavy textures - keep playful and light

## Accessibility

- Maintain WCAG AA contrast standards throughout
- Form inputs include visible labels
- Interactive elements have clear focus indicators (ring-2)
- Touch targets minimum 44x44px
- Alt text for all decorative and informative images
- Keyboard navigation for all interactive reveals