# AI Web Architect - Design Guidelines

## Design Approach
**System-Based with Modern Dev Tool References**
Drawing from Linear's precision, Vercel's elegance, and VS Code's professional dark interface. Using a custom design system optimized for dark UI with purple accent (#8b5cf6).

## Core Design Elements

### Typography
- **Primary Font**: Inter (Google Fonts) for UI, commands, and body text
- **Code Font**: JetBrains Mono for code snippets and technical displays
- **Hierarchy**: 
  - Hero/Headers: text-5xl font-bold (48px)
  - Section Titles: text-3xl font-semibold (30px)
  - Subsections: text-xl font-medium (20px)
  - Body: text-base (16px)
  - Labels/Meta: text-sm (14px)
  - Code: text-sm font-mono

### Layout System
**Spacing Units**: Consistently use 4, 6, 8, 12, 16, 24 (p-4, gap-6, mb-8, py-12, etc.)

**Dashboard Structure**:
- Fixed header (h-16) with logo, navigation, user profile
- Split-panel main area: 40% left panel (command/template), 60% right panel (live preview)
- Left panel subdivided: AI command input (top), template gallery (bottom, scrollable)
- Right panel: Full-height live preview with device toggle controls

### Component Library

**Navigation Header**:
- Full-width dark background with subtle bottom border
- Left: Logo + app name, center: nav tabs (Dashboard, Templates, Projects, Docs), right: user avatar + settings

**AI Command Panel** (Left Top):
- Glass-morphism card with purple glow border
- Large textarea with placeholder "Describe your website..."
- Action buttons row: "Generate", "Clear", "Examples" with purple primary
- Command history timeline below input
- Real-time suggestion chips

**Template Gallery** (Left Bottom):
- Grid of template cards (2 columns)
- Each card: thumbnail preview, title, category tag, "Use Template" button
- Hover state: lift effect with purple glow
- Filter tabs above grid: All, Landing, Dashboard, E-commerce, Portfolio

**Live Preview Panel** (Right):
- Device frame wrapper (desktop/tablet/mobile toggle)
- Responsive iframe container
- Top controls: device selectors, zoom controls, "Open in New Tab" button
- Loading state with animated skeleton

**Action Buttons**:
- Primary (Purple): Filled with purple bg, white text, subtle shadow
- Secondary: Purple outline, transparent bg, purple text
- Blurred buttons on images: backdrop-blur-md with semi-transparent purple bg

### Dashboard Features

**Landing Page**:
- Hero section with large heading: "Build Websites with AI"
- Subheading explaining natural language capability
- CTA: "Start Building Free" (large purple button)
- Background: Gradient mesh animation (purple/blue tones)
- Hero image: Abstract 3D visualization of AI/neural network nodes floating in space with purple accents (full-width, 70vh)

**Feature Sections** (below hero):
1. "How It Works" - 3-column grid with numbered steps, icons, descriptions
2. "AI Capabilities" - 2-column layout showing command examples with corresponding outputs
3. "Template Library" - Horizontal scrolling carousel of template categories
4. "Pricing Tiers" - 3-column comparison cards with purple highlights for recommended plan

**Footer**:
- Multi-column layout: Product links, Resources, Company, Social icons
- Newsletter signup with inline input + purple button
- Copyright and legal links

## Animations
- Subtle fade-in on scroll for feature sections
- Smooth panel resize on dashboard split adjustment
- Typing indicator in AI command input during processing
- Preview refresh transition (fade)

## Images

**Hero Image**: 
- Location: Landing page hero section, full-width background
- Description: Dark, futuristic 3D render of AI neural network with interconnected glowing purple nodes and particles floating in deep space. Should convey intelligence, connectivity, and innovation. Semi-transparent overlay to ensure text readability.

**Template Thumbnails**:
- Generated placeholder screenshots of various website types
- Clean, professional mockups showing layout diversity

**Feature Illustrations**:
- Optional: Custom illustrations showing AI interaction, command processing, live preview concepts (use icon libraries if skipping custom illustrations)

## Responsive Behavior
- Desktop (lg): Full split-panel layout
- Tablet (md): Stacked panels, collapsible command input
- Mobile: Single column, tabs to switch between command/preview panels