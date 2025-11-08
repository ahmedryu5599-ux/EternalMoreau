# Design Guidelines for Éternel Moreau Perfume E-Commerce

## Design Approach
**Luxury E-Commerce with Pharaonic Fusion**: Combining contemporary luxury retail aesthetics (inspired by high-end fragrance houses like Tom Ford, Chanel) with Ancient Egyptian design motifs. The gold and glossy black palette creates opulence while Egyptian patterns add cultural distinction.

## Core Design Elements

### Typography
- **Primary Font**: Playfair Display (serif) - for brand name "Éternel Moreau" and section headings, conveys luxury and timelessness
- **Secondary Font**: Montserrat (sans-serif) - for body text, product descriptions, and UI elements
- **Hierarchy**:
  - Brand Logo: 48px-56px, bold weight
  - Section Headings: 36px-42px, semibold
  - Product Titles: 24px-28px, medium weight
  - Body Text: 16px-18px, regular weight
  - Contact Info: 14px-16px, light weight

### Color Palette
- **Primary**: Luxurious Gold (#D4AF37, #F4D03F for highlights)
- **Secondary**: Glossy Black (#0A0A0A, #1A1A1A for depth)
- **Accents**: Deep Bronze (#CD7F32) for Egyptian motifs
- **Background**: Rich black gradient (#000000 to #1A1A1A)
- **Text**: Gold on black, white (#FFFFFF) for contrast where needed

### Layout System
**Spacing Units**: Use Tailwind's 4, 8, 12, 16, 24, and 32 units consistently
- Section padding: py-24 (desktop), py-16 (mobile)
- Card spacing: p-8
- Element margins: mb-8, mb-12 for vertical rhythm
- Grid gaps: gap-8, gap-12

### Pharaonic Design Elements
- **Hieroglyphic Borders**: Thin gold borders (1-2px) with subtle Egyptian pattern overlays on product cards and section dividers
- **Lotus Motifs**: Decorative lotus flower icons as section separators
- **Scarab Accents**: Small scarab beetle icons near CTAs or as decorative elements
- **Papyrus Texture**: Subtle texture overlay on card backgrounds (10% opacity)
- **Ankh Symbols**: Use as decorative elements in the About section or footer

## Page Structure

### Header
- Fixed navigation with semi-transparent black background (backdrop-blur)
- Left: "Mohamed Hany" in elegant gold typography
- Center: "Éternel Moreau" logo (large, prominent)
- Right: Contact number "01015899726" and shopping cart icon with item count badge
- Gold underline animation on hover for navigation items
- Thin gold border at bottom (1px)

### Hero Section
- Full-width, 90vh height
- Large hero image: Luxurious perfume bottle photography with dark, moody lighting and gold reflections
- Centered overlay text: Brand tagline with gold gradient text effect
- Subtle Egyptian hieroglyphic pattern overlay (5% opacity) across background
- Primary CTA button with gold background, black text, and subtle glow effect
- Background: Blurred backdrop behind text/buttons for legibility

### Product Gallery
- 3-column grid (desktop), 2-column (tablet), 1-column (mobile)
- Product cards with:
  - High-quality perfume bottle images on black background
  - Gold border frame with hieroglyphic corner decorations
  - Product name in Playfair Display
  - Price in gold, prominent size
  - "Add to Cart" button (gold background, black text)
  - Hover effects: Scale to 1.05, gold glow shadow, slight rotation (2deg)
  - Egyptian pattern border that appears on hover

### Shopping Cart (Sidebar/Modal)
- Slide-in panel from right
- Black background with gold accents
- Cart items list with:
  - Small product thumbnail
  - Product name and price
  - Quantity controls (+/- buttons in gold)
  - Remove item icon (gold X)
- Subtotal and total in large gold text
- Checkout button: Full-width, gold background, prominent
- Empty cart state: Ankh symbol with elegant message

### About Section
- 2-column layout (desktop): Text left, decorative image/illustration right
- Gold section divider with lotus motif
- Story text in elegant paragraphs with gold initial letter
- Papyrus texture background (subtle)
- Egyptian column illustrations framing the content
- Describe brand origin and craftsmanship philosophy

### Footer
- Full-width black background with gold top border
- 3-column layout:
  - Left: Quick links
  - Center: Contact information (phone number repeated)
  - Right: Social media icons (gold on hover)
- Bottom bar: "Powered by Ahmed Maged" centered in gold text (14px)
- Subtle hieroglyphic pattern footer background

## Component Library

### Buttons
- **Primary**: Gold background (#D4AF37), black text, rounded corners (8px), padding px-8 py-4
- **Secondary**: Black background, gold border (2px), gold text
- **Hover**: Scale 1.05, add gold box-shadow glow, brightness increase
- **Active**: Scale 0.98

### Product Cards
- Black background with subtle gradient
- Gold border (2px) with hieroglyphic corner accents
- 16:9 aspect ratio for product images
- Padding: p-6
- Hover: Lift effect (translateY -8px), enhanced shadow, border brightens

### Input Fields (Cart/Checkout)
- Black background with gold border (1px)
- Gold placeholder text
- White input text
- Focus: Gold glow, border thickens to 2px

### Icons
- Use Font Awesome (CDN) for cart, user, phone, social media
- Custom Egyptian motifs: Use as decorative SVG elements (lotus, scarab, ankh)
- Color: Gold with black outline for visibility

## Animations
- **Hover Transitions**: 0.3s ease for all interactive elements
- **Gold Shimmer**: Subtle animated gradient on hover for premium feel
- **Smooth Scroll**: Implement smooth scrolling between sections
- **Cart Slide**: 0.4s ease-in-out when opening/closing
- **Product Card Lift**: translateY with shadow enhancement on hover
- Avoid excessive motion - keep animations refined and purposeful

## Images
- **Hero Image**: Luxury perfume bottle on black velvet with dramatic gold lighting, atmospheric and moody
- **Product Images**: Individual perfume bottles on pure black background, professional studio quality with gold reflections
- **About Section**: Atmospheric image of perfume creation process or elegant bottle display with Egyptian aesthetic
- **Background Textures**: Subtle papyrus and hieroglyphic patterns as overlays (very low opacity)

## Accessibility
- Maintain WCAG AA contrast ratios (gold on black, white on black)
- Keyboard navigation for all interactive elements
- Screen reader labels for cart and navigation icons
- Focus states with gold outline (3px)

## Responsive Behavior
- Desktop (1280px+): Full 3-column product grid, expanded cart sidebar
- Tablet (768px-1279px): 2-column grid, condensed navigation
- Mobile (<768px): Single column, hamburger menu, bottom-fixed cart button, stacked About section

This design creates a luxurious, culturally rich shopping experience that honors both modern e-commerce best practices and Ancient Egyptian aesthetics.