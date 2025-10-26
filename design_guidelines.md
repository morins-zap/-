# Design Guidelines: Business Profile API Service

## Design Approach

**Selected Approach:** Utility-Focused Design System  
**Rationale:** This is a developer-facing API tool requiring clear functionality and minimal interface for testing endpoints. We'll use a stripped-down, function-first design inspired by tools like Postman and API documentation pages.

---

## Core Design Elements

### A. Typography
- **Primary Font:** `'Inter', system-ui, sans-serif` (via Google Fonts CDN)
- **Monospace Font:** `'JetBrains Mono', 'Courier New', monospace` (for code/JSON display)
- **Hierarchy:**
  - Page Title: `text-3xl font-bold` 
  - Section Headers: `text-xl font-semibold`
  - Labels: `text-sm font-medium`
  - Body Text: `text-base`
  - Code Blocks: `text-sm font-mono`

### B. Layout System
- **Spacing Units:** Consistent use of Tailwind units: `2, 4, 6, 8, 12, 16`
- **Container:** `max-w-4xl mx-auto px-8`
- **Section Padding:** `py-12` on desktop, `py-8` on mobile
- **Component Spacing:** `space-y-6` for vertical stacking

### C. Component Library

#### 1. API Testing Interface
- **Input Form:**
  - Three text input fields (Business Name, City, Category) with clear labels
  - Inputs use: `w-full px-4 py-3 rounded-lg border-2`
  - Submit button: `px-8 py-3 rounded-lg font-semibold`
  
- **Response Display:**
  - JSON output in scrollable code block
  - Pre-formatted text with syntax highlighting consideration
  - Container: `bg-slate-50 rounded-lg p-6 overflow-auto max-h-96`
  - Use `<pre><code>` tags with `whitespace-pre-wrap`

#### 2. Documentation Section
- **API Endpoint Display:**
  - Show endpoint URL in monospace: `GET /get-profile`
  - Parameter table with three columns: Name | Type | Description
  - Example request URL clearly displayed
  
- **Status Indicators:**
  - Success state: Small badge with checkmark
  - Loading state: Spinner with "Processing..." text
  - Error state: Alert box with error message

#### 3. Navigation/Header
- **Simple Top Bar:**
  - Left: Project title "Business Profile API"
  - Right: API status indicator
  - Height: `h-16` with bottom border
  - Sticky positioning: `sticky top-0 z-10`

#### 4. Footer
- **Minimal Footer:**
  - API usage note
  - Links to Tavily and Claude documentation
  - Height: `py-6`

---

## Page Structure

### Single-Page Layout:

1. **Header Section** (`h-16`)
   - Project title and subtitle
   - Status indicator

2. **Hero/Introduction** (`py-12`)
   - Brief explanation of the API (2-3 sentences)
   - Key features in bullet points

3. **Interactive Testing Panel** (`py-8`)
   - Form inputs in single column
   - Large submit button
   - Response display area below

4. **API Documentation** (`py-12`)
   - Endpoint details
   - Request parameters table
   - Response format example (sample JSON)
   - Example cURL command

5. **Footer** (`py-6`)
   - Credits and links

---

## Interaction Patterns

- **Form Submission:** Disable button during API call, show loading state
- **Response Display:** Fade-in animation when JSON appears (`transition-opacity duration-300`)
- **Error Handling:** Display error message above response area with clear styling
- **Copy-to-Clipboard:** Button next to JSON output for easy copying

---

## Responsive Behavior

- **Desktop (lg+):** Single column, max-width container centered
- **Tablet (md):** Maintain single column, reduce padding to `px-6`
- **Mobile:** Stack all elements vertically, reduce font sizes slightly, use `px-4`

---

## Accessibility

- All form inputs have associated `<label>` elements
- ARIA labels for status indicators
- High contrast text on all backgrounds
- Keyboard navigation support for form
- Focus states clearly visible with ring utilities

---

## Technical Notes

- **No color specifications** (handled separately)
- **RTL Support:** Add `dir="rtl"` support for Hebrew text in inputs/responses
- **JSON Formatting:** Use `JSON.stringify(data, null, 2)` for readable output
- **Loading States:** Simple spinner or pulsing animation during API calls

---

This design prioritizes **clarity, functionality, and ease of testing** over visual flourish, appropriate for a developer-facing API tool.