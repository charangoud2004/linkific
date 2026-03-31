# Blog Layout Project

## What I Learned

This project combined multiple layout techniques - CSS Grid for the main layout, Flexbox for components, and responsive design principles to create a functional blog structure.

## Key Takeaways

### Layout Architecture
- Main container uses CSS Grid: `grid-template-columns: 1fr 300px`
- Blog posts section uses Flexbox for vertical stacking
- Sidebar widgets also use Flexbox for organization
- Everything collapses to single column on mobile

### Design Elements
- Sticky navigation that stays visible while scrolling
- Category badges with background colors
- Post metadata (date and category) in a flex row
- Left border on posts for visual interest

### Responsive Challenges
- Sidebar needs to move below posts on mobile
- Navigation needs to adapt for smaller screens
- Text sizes need adjustment for readability

## Features
- Multi-column layout (posts + sidebar)
- Sticky navigation bar
- Blog post cards with metadata
- Sidebar widgets (categories, recent posts, subscribe)
- Responsive design for all screen sizes

## What Worked Well
- CSS Grid made the layout switch from 2 columns to 1 very simple
- Flexbox kept everything aligned properly
- Color scheme with gradients looks modern

## Challenges
- Getting the sidebar to look good on mobile took some tweaking
- Had to adjust padding and margins for different screen sizes
- Navigation spacing needed careful attention

## Future Improvements
- Add actual blog post content
- Implement search functionality
- Add pagination for posts
- Create individual post pages
- Add comments section
