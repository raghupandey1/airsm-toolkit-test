# Design Guidelines: AI Readiness Skills Mission Toolkit App

## Design Approach

**Selected Approach**: Design System - Productivity Tool Pattern

**References**: Linear, Notion, Asana - modern task management and productivity tools

**Rationale**: This is a utility-focused application for busy school administrators who need to efficiently track and complete mission actions. The design prioritizes clarity, organization, and progress visualization over visual flourish.

**Core Principles**:
- Information hierarchy that guides principals through sequential steps
- Clear progress indicators to motivate completion
- Professional appearance suitable for educational leadership
- Efficient navigation between toolkit sections and action items

---

## Typography

**Font Stack**: 
- Primary: Inter (via Google Fonts CDN)
- Fallback: system-ui, -apple-system, sans-serif

**Hierarchy**:
- Page Titles: text-3xl, font-bold
- Section Headers: text-2xl, font-semibold  
- Subsection Titles: text-xl, font-semibold
- Body Text: text-base, font-normal
- Labels/Meta: text-sm, font-medium
- Small Print: text-xs, font-normal

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-4 to p-6
- Section spacing: gap-6 to gap-8
- Card spacing: p-6
- List item spacing: gap-4

**Container Strategy**:
- Main content: max-w-7xl mx-auto
- Sidebar: w-64 (fixed width)
- Content panels: max-w-4xl for readability

---

## Component Library

### Navigation
**Sidebar Navigation** (left side, fixed):
- Mission phases as expandable sections
- Active state with subtle indicator
- Compact icon + text format
- Progress percentage per section
- Icons from Heroicons (via CDN)

**Top Bar**:
- School name/logo area (left)
- Overall mission progress indicator (center)
- User profile/settings (right)
- Height: h-16

### Dashboard Components

**Progress Card**:
- Large percentage display
- Ring/circular progress indicator
- Breakdown by phase (Preparing, Step 1-3, Completion)
- "Actions Completed: X/Y" count

**Phase Summary Cards** (grid layout):
- Card per mission phase
- Phase name and icon
- Progress bar
- Completed/total actions count
- Quick link to view details

### Action Tracking

**Action List Item**:
- Checkbox for completion status
- Action title (bold, clickable)
- Brief description
- Status badge (Not Started/In Progress/Completed)
- Completion date (when marked complete)
- Expand/collapse for full details

**Action Detail View**:
- Full action instructions from toolkit
- Requirements checklist
- Resource links (downloads, videos)
- Notes/comments section
- Status selector dropdown
- Date completed field
- "Mark Complete" primary button

### Progress Visualization

**Section Progress Bar**:
- Horizontal bar showing completion percentage
- Segmented to show individual actions
- Labeled with percentage

**Overall Mission Progress**:
- Large circular/ring progress indicator
- Percentage in center
- Phase breakdown around ring (optional)

### Content Display

**Toolkit Reference Cards**:
- Organized by section/subsection
- Collapsible accordion pattern
- Clean typography for readability
- Inline links to resources
- Download buttons for PDFs/media

### Forms & Inputs

**Checkbox Inputs**: 
- Standard size with clear active/checked states
- Aligned left with label text

**Text Inputs/Textareas** (for notes):
- Clear borders with focus states
- Proper padding (p-3)
- Full-width in forms

**Buttons**:
- Primary: Solid fill for main actions
- Secondary: Outline style for secondary actions
- Sizes: Default (px-4 py-2), Large (px-6 py-3)
- Icons from Heroicons positioned left or right of text

### Status Badges
- Small rounded pills
- "Not Started": neutral styling
- "In Progress": accent/info styling  
- "Completed": success/green styling
- Text: text-xs, font-medium

---

## Images

**No hero image needed** - this is a dashboard/productivity application focused on functionality.

**Icons only**: Use Heroicons throughout for:
- Navigation items (clipboard, chart-bar, academic-cap, trophy icons)
- Action status indicators (check-circle, clock, x-circle)
- Phase identifiers (lightbulb for awareness, clipboard-check for audit, rocket for action)
- Download/external link indicators

---

## Layout Structure

**Main Application Layout**:
- Fixed sidebar (left): 256px width, full height
- Top bar: Full width, h-16
- Main content area: Remaining space, scrollable, p-6 to p-8

**Dashboard View** (default):
- Overall progress card (prominent, top)
- Phase summary cards (2x2 or 3-column grid below)
- Recent activity list

**Toolkit Section View**:
- Section header with progress indicator
- Action list (vertical stack)
- Each action expandable to show details

**Action Detail View**:
- Breadcrumb navigation at top
- Two-column layout on desktop: Instructions (left 2/3) | Status/tracking (right 1/3)
- Single column on mobile

---

**Animations**: None - focus on instant feedback and clarity