# Project: Event Display System with Vue 3

## Context
- Stack: Vue 3, Bootstrap 5
- See index.html for coding style reference
- Data will be fetched from an API (example structure in mounted() section)

## Requirements

### Display
- Show events as Bootstrap cards in landscape orientation
- Images on left with rounded corners, fitting neatly in card
- Content on right: event title, hub name, category, day of week, start/end times
- Format times as 12-hour clock (no ":00" for on-the-hour times, include am/pm)
- All cards same height (based on tallest card)
- Use grid or flexbox (whichever is more appropriate)
- Minimal styling: rounded borders on cards
- Fully accessible and responsive

### Event Description
- Format: don't worry about the format. Just use the map with renderObj as I have
- Render using existing renderObj() method

### Filtering & Search
- Text search input: filters by entryTitle and eventHTML
- Category checkboxes: options include "baby", "toddler","weaning"
- Search and filter work together (AND logic)

### Hub Tabs
- Bootstrap tabs component
- One tab per hub (use "Congleton" to prove concept)
- search and filter reset on tab switch

### Testing
- Create 2-3 additional mock entries matching the schema
- Use placeholder images


