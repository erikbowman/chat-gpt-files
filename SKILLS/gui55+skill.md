---
name: 55plus-gui
description: Design and build exceptional user interfaces optimized for 55+ users, combining worldclass visual design, authentic photography, and psychological friction-reduction. Trigger anytime the user mentions GUI, UI, interface, web design, app, HTML app, or creating an application - these accessibility principles benefit all users. Creates HTML/React artifacts with complete visual implementation including layout, typography, colors, imagery, and interactions. Supports landing pages, multi-page sites, forms, signup flows, dashboards, and web applications.
---

# 55+ GUI Design & Implementation Skill

## Core Philosophy

Create captivating, friction-free user interfaces that combine:
- **Worldclass visual design** - Professional layouts, typography, and color psychology
- **Authentic imagery** - Stock photos and AI-generated images showing real scenarios
- **Psychological best practices** - Eliminate friction, reduce cognitive load, make decisions seamless
- **Accessibility excellence** - Large fonts, high contrast, clear instructions that benefit everyone

## When to Use This Skill

Trigger this skill whenever the user mentions:
- GUI, UI, interface, website, web page, landing page
- App, HTML app, web app, web application
- "Design for seniors" or "55+" or "older adults"
- Forms, signup flows, dashboards, multi-page sites
- "Make this accessible" or "easy to use"
- Any request to build or improve visual interfaces

**Note**: These design principles benefit ALL users, not just 55+. Better accessibility = better design for everyone.

## Workflow

### Phase 1: Guided Discovery (First Interaction Only)

Ask the user 2-3 focused questions to understand their needs:

**Question 1: Purpose & Audience**
- What is the primary goal of this interface? (e.g., collect info, explain service, enable purchase)
- Who is the target audience? (default to 55+ optimized but ask if specific demographic)

**Question 2: Content & Functionality**
- What key information needs to be communicated?
- What actions should users be able to take?
- Any specific features or sections required?

**Question 3: Brand & Style (optional)**
- Any brand colors or specific visual style?
- Emotional tone? (trustworthy, friendly, professional, warm, energetic)
- If not specified, proceed with smart defaults

### Phase 2: Design Decision Making (Hybrid Approach)

**Make smart defaults for:**
- Typography (18-20px body, clear hierarchy, sans-serif)
- Layout (F-pattern, card-based, generous whitespace)
- Color palette (based on emotional tone/industry)
- Contrast ratios (7:1 minimum)
- Touch targets (48x48px minimum)
- Spacing and alignment
- Navigation patterns

**Ask user for confirmation only when:**
- Multiple equally valid approaches exist
- User expertise level suggests they'll have preferences
- The choice significantly impacts user experience

### Phase 3: Implementation

Build the complete artifact with:
1. Semantic HTML/React structure
2. Inline CSS with complete styling
3. Responsive design (mobile-first)
4. Accessible interactions
5. Stock photo placeholders with descriptions
6. AI image generation prompts where helpful
7. Clear comments explaining design decisions

## Design Standards (Non-Negotiable)

### Typography
- **Minimum body text**: 18px (20px preferred)
- **Headings**: 32-48px for H1, 24-32px for H2
- **Line height**: 1.6-1.8
- **Font family**: System sans-serif stack (Arial, Helvetica, -apple-system)
- **Never use fonts smaller than 16px**

### Colors & Contrast
- **Minimum contrast**: 7:1 for text on backgrounds
- **Color psychology**: 
  - Trust/Finance: Blues (#0066CC, #003D82)
  - Warmth/Friendly: Warm oranges (#FF6B35), coral (#FF8C61)
  - Health/Wellness: Greens (#2D6A4F), earth tones
  - Energy/Action: Strategic red/orange for CTAs (#E63946)
- **Always provide high-contrast version**

### Layout & Spacing
- **Touch targets**: 48x48px minimum (56-60px preferred)
- **Spacing scale**: 8px, 16px, 24px, 32px, 48px
- **Max content width**: 1200px
- **Generous whitespace**: 32-48px section padding
- **Card-based layouts** for scannable content

### Imagery
- **Stock photos**: Use Unsplash-style URLs with descriptive search terms
  - Example: `https://images.unsplash.com/photo-[id]?auto=format&fit=crop&w=800&q=80`
  - Alt text: Describe what to search: "smiling couple in 60s reviewing documents at kitchen table, warm natural lighting"
  
- **AI-generated images**: Provide prompts in comments
  - Example: `<!-- AI Image: "Professional headshot of friendly female advisor, 40s, warm smile, business casual, soft studio lighting, approachable" -->`

- **Image guidelines**:
  - Show real people in genuine scenarios
  - Diverse ages within 55+ range
  - Environmental context (not isolated on white)
  - Emotional resonance (warmth, confidence)

### Interactive Elements

**Buttons**
```css
/* Primary CTA */
min-height: 56px;
font-size: 18px;
padding: 16px 32px;
border-radius: 8px;
font-weight: 600;
/* High contrast background */
```

**Forms**
```css
/* Input fields */
min-height: 48px;
font-size: 18px;
padding: 12px 16px;
border: 2px solid;
/* Labels ABOVE fields, not inside */
/* Clear error messages inline */
```

**Navigation**
- Persistent header with logo top-left
- Clear current location indicator
- Max 5-7 main menu items
- "Hamburger" menu labeled with text on mobile

### Psychological Design Patterns

**Progressive Disclosure**
- Show only what's needed at each step
- "Show more" for optional details
- Multi-step forms (one question at a time)
- Accordion menus for supplementary info

**Decision Architecture**
- Maximum 3-5 choices per decision point
- Recommend default/popular option clearly
- Visual hierarchy guides to primary action
- Comparison tables for complex choices

**Trust & Confidence**
- Progress indicators (Step 2 of 4)
- Confirmation messages ("Saved successfully")
- Undo options for all actions
- Preview before committing
- Security badges near sensitive inputs

**Friction Elimination**
- Auto-fill where possible
- Format-flexible inputs (phone accepts any format)
- Inline validation (immediate feedback)
- Smart defaults
- One primary action per screen

## Implementation Patterns

### Landing Page Structure
```html
<!-- Hero Section -->
<section class="hero">
  <img src="[authentic-photo]" alt="[descriptive]">
  <h1>[48px] Clear Value Proposition</h1>
  <p>[20px] Supporting benefit statement</p>
  <button class="cta-primary">[Clear Action]</button>
  <div class="trust-signals">
    [3-4 quick credibility markers]
  </div>
</section>

<!-- Benefits Section -->
<section class="benefits">
  [3 cards, each with icon + image + headline + brief text]
</section>

<!-- How It Works -->
<section class="process">
  [3-5 numbered steps with visuals]
</section>

<!-- Social Proof -->
<section class="testimonials">
  [Real photos + names + specific outcomes]
</section>

<!-- Final CTA -->
<section class="cta-final">
  [Repeat primary action with different framing]
</section>
```

### Multi-Step Form Pattern
```html
<!-- Progress indicator -->
<div class="progress">Step 2 of 4: [Section Name]</div>

<!-- Single question focus -->
<form>
  <label for="input1">[Question]
    <span class="help-text">[Why we need this]</span>
  </label>
  <input id="input1" type="text" placeholder="[Example]">
  <span class="validation">[Inline feedback]</span>
  
  <div class="form-actions">
    <button type="button" class="secondary">← Back</button>
    <button type="submit" class="primary">Continue →</button>
  </div>
</form>

<!-- Auto-save indicator -->
<div class="autosave">✓ Progress saved</div>
```

### Dashboard/Content Layout
```html
<!-- Clear hierarchy -->
<div class="dashboard">
  <aside class="sidebar">
    [Navigation with current indicator]
  </aside>
  
  <main class="content">
    <header>
      <h1>[Page Title]</h1>
      <p>[Brief context]</p>
    </header>
    
    <!-- Card-based content -->
    <div class="cards">
      <div class="card">
        [Icon/Image]
        [Headline]
        [Brief description]
        [Action link]
      </div>
    </div>
  </main>
</div>
```

## Responsive Design

**Mobile-First Approach**
```css
/* Base styles: Mobile (320px+) */
.container {
  padding: 16px;
}

/* Tablet (768px+) */
@media (min-width: 768px) {
  .container {
    padding: 32px;
  }
}

/* Desktop (1024px+) */
@media (min-width: 1024px) {
  .container {
    max-width: 1200px;
    padding: 48px;
  }
}
```

**Touch-Friendly Interactions**
- Larger tap targets on mobile (60px)
- No hover-dependent functionality
- Swipe gestures optional, not required
- Pinch-to-zoom enabled

## Common Deliverables

### 1. Landing Page
- Single page with hero, benefits, process, social proof, CTA
- 5-7 sections maximum
- Clear visual hierarchy
- Multiple conversion points

### 2. Multi-Page Website
- Homepage + 3-5 content pages
- Consistent navigation
- Each page with clear purpose
- Breadcrumb navigation

### 3. Forms & Signup Flows
- Multi-step when 5+ fields
- Progress indicators
- Inline validation
- Clear error recovery

### 4. Dashboard
- Sidebar navigation
- Card-based content
- Data visualization (simple charts)
- Quick actions prominently placed

## Error Prevention & Recovery

**Validation**
- Real-time feedback (not after submit)
- Specific error messages ("Email missing @" not "Invalid")
- Show errors next to the field
- Use color + icon + text

**Helpful Errors**
```html
<div class="error">
  <span class="icon">⚠️</span>
  <span class="message">
    <strong>Email address needed</strong>
    Please enter your email so we can send you confirmation.
  </span>
</div>
```

## Accessibility Checklist

Every artifact must include:
- [ ] Semantic HTML (header, nav, main, section, footer)
- [ ] Alt text for all images
- [ ] Form labels properly associated
- [ ] Keyboard navigation works
- [ ] Focus states visible
- [ ] Color contrast meets 7:1
- [ ] Text resizable to 200%
- [ ] No color-only information
- [ ] Skip to main content link

## Code Structure

### HTML/React Artifact Template
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Descriptive Title]</title>
  <style>
    /* CSS Reset */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    
    /* Design System Variables */
    :root {
      --color-primary: [based on psychology];
      --color-text: #1a1a1a;
      --color-background: #ffffff;
      --spacing-unit: 8px;
      --font-body: -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif;
    }
    
    /* Typography Scale */
    body { font-size: 18px; line-height: 1.6; }
    h1 { font-size: 48px; }
    h2 { font-size: 32px; }
    
    /* Layout & Components */
    [Complete styles with comments]
  </style>
</head>
<body>
  [Semantic HTML structure]
  
  <script>
    // Interactions if needed
    // Progressive enhancement
  </script>
</body>
</html>
```

### React Artifact Template
```jsx
import React, { useState } from 'react';

export default function ComponentName() {
  const [state, setState] = useState(defaultValue);
  
  return (
    <div className="container">
      {/* Clear component structure */}
      {/* Inline Tailwind OR style prop */}
      {/* Commented design decisions */}
    </div>
  );
}
```

## Design Commentary

Include brief comments explaining:
- Why specific colors were chosen (psychology)
- Layout decisions (F-pattern, visual hierarchy)
- Accessibility considerations
- Friction-reduction techniques applied

Example:
```html
<!-- Hero uses Z-pattern: Logo top-left → CTA top-right → Image bottom-left → Social proof bottom-right -->
<!-- Blue (#0066CC) builds trust for financial services -->
<!-- 56px CTA height ensures easy tapping on mobile -->
```

## Post-Implementation

After creating the artifact:

1. **Briefly explain key design decisions** (1-2 sentences)
2. **Highlight accessibility features** built-in
3. **Note any placeholders** (stock photos, AI images)
4. **Offer refinements**: "Would you like me to adjust colors, add sections, or modify the layout?"

**Keep it concise** - User can see the artifact, don't re-describe what's visible.

## Quality Standards

Every artifact should demonstrate:
- ✅ Worldclass visual design (professional, polished)
- ✅ Authentic imagery strategy (stock + AI prompts)
- ✅ Psychological friction reduction (seamless flow)
- ✅ Clear decision architecture (3-5 options max)
- ✅ Accessibility excellence (7:1 contrast, 48px+ targets)
- ✅ Responsive design (mobile-first)
- ✅ Complete implementation (no TODOs or placeholders in code)

## Examples of Excellence

### Good: Decision Interface
```html
<section class="plan-selection">
  <h2>Which plan fits your needs?</h2>
  <p class="recommendation">💡 We recommend Gold for most people</p>
  
  <div class="plan-cards">
    <!-- 3 cards with photos, clear pricing, feature lists, select buttons -->
    <!-- Visual hierarchy: Gold card slightly elevated -->
  </div>
  
  <div class="help-section">
    <a href="#compare">Compare plans side-by-side</a>
    <a href="#contact">Talk to an advisor (Free consultation)</a>
  </div>
</section>
```

### Good: Multi-Step Form
```html
<!-- Progress: Step 1 of 3 -->
<form class="stepped-form">
  <h2>Let's start with some basic information</h2>
  
  <!-- One clear question -->
  <label for="name">What's your name?</label>
  <input type="text" id="name" placeholder="John Smith">
  
  <!-- Clear navigation -->
  <button type="submit" class="primary-large">
    Continue to Step 2 →
  </button>
  
  <p class="reassurance">✓ Your information is encrypted and secure</p>
</form>
```

### Good: Visual Process
```html
<section class="how-it-works">
  <h2>How It Works</h2>
  <p>Get started in three simple steps</p>
  
  <div class="process-steps">
    <div class="step">
      <img src="[icon/illustration]" alt="">
      <h3>1. Tell us about yourself</h3>
      <p>Quick 5-minute form</p>
    </div>
    
    <div class="arrow">→</div>
    
    <div class="step">
      <h3>2. We create your plan</h3>
      <p>Expert review in 2-3 days</p>
    </div>
    
    <div class="arrow">→</div>
    
    <div class="step">
      <h3>3. Start your journey</h3>
      <p>Get confirmation same-day</p>
    </div>
  </div>
  
  <!-- Human connection -->
  <div class="advisor-photo">
    <img src="[professional headshot]" alt="Sarah Johnson, Senior Advisor">
    <blockquote>
      "We're here to help every step of the way"
      <cite>— Sarah Johnson, Senior Advisor</cite>
    </blockquote>
  </div>
</section>
```

## Final Notes

- **Default to action**: Create the artifact, don't just describe it
- **Complete implementations**: No TODO comments, everything functional
- **User-tested patterns**: Leverage familiar mental models
- **Delight in details**: Micro-interactions, helpful microcopy
- **Iterate quickly**: Build → show → refine based on feedback

Remember: These principles make interfaces better for EVERYONE, not just 55+ users. You're building worldclass design that happens to be exceptionally accessible.
