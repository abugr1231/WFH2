# Design Guidelines: Wheeling for Healing Nonprofit Website

## Design Approach
**Reference-Based Approach**: Drawing inspiration from modern nonprofit and social impact sites like Charity: Water, The Ocean Cleanup, and linear.app's clean design philosophy. Focus on emotional storytelling balanced with data-driven impact metrics, creating trust through transparency while maintaining visual warmth.

## Core Design Principles
1. **Hope & Action**: Every visual element should inspire hope while providing clear pathways to contribute
2. **Transparency First**: Display impact metrics prominently to build donor trust
3. **Accessibility & Clarity**: Clean layouts with strong hierarchy ensure all users can engage easily
4. **Community-Focused**: Design celebrates riders, volunteers, and patients as heroes of the story

## Color Palette

### Light Mode
- **Primary Brand**: 220 70% 50% (Blue - hope, trust, medical care)
- **Background**: 0 0% 100% (Pure white)
- **Foreground**: 222 47% 11% (Nearly black text)
- **Muted Background**: 210 40% 96% (Soft blue-gray)
- **Muted Foreground**: 215 16% 47% (Medium gray)
- **Border**: 214 32% 91% (Light borders)

### Dark Mode
- **Primary**: 217 91% 60% (Brighter blue)
- **Background**: 222 47% 11% (Deep charcoal)
- **Foreground**: 210 40% 98% (Off-white)
- **Muted Background**: 217 33% 17% (Darker surface)
- **Muted Foreground**: 215 20% 65% (Medium gray)

### Accent Colors
- **Success/Impact**: 142 76% 36% (Green for positive outcomes)
- **Warmth/Community**: 24 70% 50% (Orange for human connection - use sparingly)

## Typography

**Font Families** (via CDN):
- Primary: 'Inter' or system font stack for body text
- Display: 'Inter' at bold weights (700-900) for headings

**Type Scale**:
- Hero H1: text-4xl md:text-6xl (2.25rem/3.75rem), font-extrabold, tracking-tight
- Section H2: text-3xl md:text-4xl (1.875rem/2.25rem), font-bold, tracking-tight
- Card H3: text-lg md:text-xl (1.125rem/1.25rem), font-semibold
- Body: text-base md:text-lg (1rem/1.125rem), text-muted-foreground
- Small/Caption: text-sm (0.875rem)

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 3, 4, 6, 8, 10, 16, 20, 24
- Section padding: py-16 md:py-24
- Container horizontal: px-4 sm:px-6 lg:px-8
- Card padding: p-6
- Gap between elements: gap-3, gap-6, gap-8, gap-10

**Container Widths**:
- Max width: max-w-7xl (1280px) for main content
- Text content: max-w-prose (~65ch)
- Full-width sections with constrained inner containers

**Grid Patterns**:
- Stats: 4-column grid (md:grid-cols-4)
- Features/Programs: 2-4 columns (md:grid-cols-2 lg:grid-cols-4)
- Stories/Testimonials: 3-column (md:grid-cols-3)
- Content sections: 2-column alternating (lg:grid-cols-2)

## Component Library

### Navigation
- Sticky header with backdrop-blur and border-b
- Logo: Icon + text combination (h-9 w-9 rounded-xl border icon, text-lg font-bold)
- Desktop nav: Horizontal links with hover:underline
- CTAs: Ghost button for secondary, primary button for main action

### Hero Section
- Two-column grid (md:grid-cols-2 md:items-center)
- Left: Pill label, H1, description, multiple CTAs, feature pills
- Right: Placeholder card with gradient border treatment (aspect-[4/3], rounded-2xl)
- Background: Subtle gradient blur effect (absolute positioning, primary/10 opacity, blur-3xl)

### Stat Cards
- Center-aligned with large numbers (text-4xl md:text-5xl font-extrabold)
- Muted label text below (text-sm md:text-base)
- 4-column grid on desktop, stack on mobile

### Content Cards
- Border with subtle shadow
- Rounded corners (rounded-lg or rounded-xl)
- Padding: p-6
- Image placeholders: aspect-[4/3] with rounded-lg and bg-muted
- Icon + title combinations with gap-3

### Pills/Tags
- Small rounded-full badges
- Border with bg-background/70 backdrop-blur
- Icon + text, inline-flex items-center gap-2
- Text: text-sm

### Buttons
- Primary: Solid with shadow
- Outline: Transparent with border (use backdrop-blur on images)
- Ghost: Minimal for tertiary actions
- Sizes: sm, default, lg
- Icons: Paired with mr-2 spacing (h-5 w-5)

### Forms (Newsletter/Contact)
- Two-column layout on desktop (lg:grid-cols-2)
- Left: Form fields with labels
- Right: Contextual info, office hours, contact methods
- Input styling: Consistent with shadcn/ui defaults
- Submit button: Primary variant

### Footer
- Multi-column layout (md:grid-cols-4)
- Sections: About, Quick Links, Programs, Contact
- Newsletter signup integrated
- Social links with icon-only buttons
- Copyright and legal links at bottom

## Images

**Hero Section**: 
- Placeholder card showing St. George Flagship Ride preview
- Replace with: High-quality photo of group cyclists on scenic route, warm lighting, community energy visible
- Treatment: Subtle gradient border overlay, rounded-2xl

**Impact Stories Section**:
- Three cards, each with aspect-[4/3] image
- Replace with: Real patient/rider testimonial photos (anonymized if needed)
- Could include: Riders on route, patients smiling, team at hospital visit, fundraising events

**Programs Section**:
- Currently icon-based (maintain this - no images needed)

**Flagship Ride Section**:
- Large hero-style image of scenic St. George cycling routes
- Include: Maps, elevation profiles, or event photos from previous rides

## Animations
Use sparingly via framer-motion:
- Hero fade-in: initial={{ opacity: 0, y: 20 }}, animate={{ opacity: 1, y: 0 }}
- Stagger delays for hero elements (0.1s increments)
- No scroll animations, hover effects, or loading states
- Keep page feel grounded and professional

## Accessibility Notes
- Maintain WCAG AA contrast ratios minimum
- Dark mode: Ensure form inputs and text fields maintain consistent dark styling
- All interactive elements have clear focus states
- Icon-only buttons include aria-labels