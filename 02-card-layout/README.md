# Card Layout Project

## What I Learned

Building this project taught me how to create a scalable card-based layout that works across all devices using CSS Grid.

## Key Takeaways

### CSS Grid Implementation
- Used `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))` for responsive columns
- Cards automatically reflow based on available space
- `gap` property for consistent spacing between cards

### Card Design
- Flexbox inside cards to align content vertically
- `flex-grow: 1` on paragraph to push button to bottom
- Box shadows for depth and hover effects
- Transform on hover for interactive feel

### Responsive Behavior
- Desktop: 3-4 cards per row
- Tablet: 2 cards per row
- Mobile: 1 card per row
- All adjustments happen automatically with CSS Grid

## Features
- 6 product cards in responsive grid
- Hover animations (lift effect)
- Price display and action buttons
- Consistent spacing and alignment
- Mobile-optimized layout

## Challenges I Faced
- Initially struggled with making buttons stick to bottom of cards
- Solved by using flexbox with `flex-grow` on the description
- Had to adjust gap sizes for mobile to prevent cramping

## What I'd Add Next
- Product images with proper aspect ratios
- Star ratings for products
- Add to cart functionality with JavaScript
- Filter/sort options
