# CoreCred Design Guidelines

## Design Philosophy
**Foundation**: Material Design with security-focused customizations for enterprise credibility.

**Core Principles**:
- Security Through Clarity: Communicate trust in every interaction
- Information Transparency: Simplify complex blockchain concepts
- Progressive Disclosure: Advanced features accessible, not overwhelming
- Enterprise Professionalism: Trustworthy aesthetic for legal/medical contexts

---

## Typography

**Fonts**:
- Primary: Inter (Google Fonts) - data-dense interfaces
- Monospace: JetBrains Mono - wallet addresses, encryption keys, technical data

**Scale**:
```
Hero (marketing only): text-5xl/6xl font-bold
Page Titles: text-3xl font-semibold
Section Headers: text-xl font-semibold
Card Titles: text-lg font-medium
Body: text-base font-normal
Technical Data: text-sm font-mono
Labels: text-sm font-medium uppercase tracking-wide
Helper Text: text-xs font-normal
```

---

## Layout & Spacing

**Spacing Units**: 2, 3, 4, 6, 8, 12, 16, 24
- Micro (related elements): 2-3
- Component internal: 4-6
- Sections: 8-12-16
- Page-level: 16-24

**Grid System**:
```html
Container: max-w-7xl mx-auto px-4 sm:px-6 lg:px-8
Dashboard: 12-col grid → sidebar (3 cols) + main (9 cols)
File Grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6
```

**Responsive**: Mobile-first (sm: md: lg: xl:)

---

## Components

### Navigation

**Top Nav**: 
- Fixed bar, h-16, px-6
- Wallet address: Truncated monospace (0x7a3f...9d2c)
- Connection status badge

**Sidebar** (logged-in):
- w-64 desktop, collapsible mobile drawer
- Heroicons outline style
- Active state: subtle background + semibold
- Sections: My Files, Shared With Me, Access Logs, Settings

### File Management

**Upload Zone**:
```html
border-2 border-dashed rounded-lg
Icon: arrow-up-tray (48px)
Primary CTA + "or browse" secondary
Progress: percentage + filename during upload
```

**File Card**:
```html
rounded-lg elevated
Icon + name + size + date
Encryption badge (Encrypted/Shared/Expired)
Share count badge if active
Three-dot menu: Share, View Audit, Revoke, Delete
```

**List View**:
- Columns: Name, Size, Uploaded, Shares, Status, Actions
- Sortable headers, h-16 rows
- Hover states

### Sharing & Access

**Share Modal**:
```html
max-w-2xl, backdrop-blur-sm
Sections with spacing-8:
- Wallet input (monospace, ENS validation)
- Expiration: Dropdown (1h/24h/7d/30d/Custom) + date picker
- Permission preview card
- Primary CTA: Generate Share Link (full-width or right-aligned)
```

**Active Shares**:
- Card: Recipient (truncated), Expires in X, Access count
- Progress bar for time remaining
- Actions: View Audit, Revoke (destructive styling)

### Audit Log

**Table**:
- Fixed header on scroll
- Columns: Timestamp, User (wallet), Action, File, Duration
- Timestamps: "2 hours ago" (hover for exact)
- Truncated wallets + copy icon
- Export: Download CSV button
- Filters: Date range, file, user

**Summary Cards**:
```html
grid-cols-1 md:grid-cols-4 gap-6
Metrics: Total Views, Unique Viewers, Most Accessed, Last Activity
Large number + icon + label
```

### Forms & Inputs

**Text Input**:
```html
h-12 px-4 border rounded-lg
Focus: ring-2
Label: text-sm font-medium mb-2
Helper: text-xs below
```

**Select**: Match input styling + chevron icon

### Buttons

**Sizing**: h-12 px-6, rounded-lg, font-semibold text-base

**Variants**:
- Primary: Solid fill
- Secondary: border-2 outline
- Destructive: Danger styling + confirmation modal
- Icon: w-10 h-10 square (with tooltip)

### Feedback

**Toasts**:
- Top-right fixed, rounded-lg
- Icon + message + close
- Variants: Success, Error, Info
- Auto-dismiss: 5s

**Loading**:
- Skeleton loaders for cards/tables
- Inline spinner for buttons
- Progress bars for uploads

**Empty States**:
```html
Centered: icon (64px) + headline + text + CTA
Example: "No files yet. Upload your first secure file"
```

### Security Indicators

**Encryption Badge**: `rounded-full px-3 py-1` + "AES-256 Encrypted"

**Blockchain Badge**: Icon + "Verified on BlockDAG"

**Trust Icons**: Lock (security), Shield (features), Checkmark (verified)

---

## Page Layouts

### Landing Page

**Hero** (h-screen or min-h-[600px]):
```html
Split: Left (60%): Headline + subheadline + dual CTAs
       Right (40%): Blockchain/security illustration
Headline: "Your Files. Your Control. Mathematically Proven."
CTAs: "Get Started" + "See How It Works"
Trust line: "Bank-Level Encryption • Blockchain Verified • Zero-Knowledge"
```

**Problem**: 2-column comparison table (Traditional vs CoreCred)

**How It Works**: 3-column numbered cards (Upload → Share → Track)

**Use Cases**: Tabs/cards for Medical, Legal, Business with testimonials

**Features**: 4-col grid (2 tablet, 1 mobile) - E2E Encryption, Time-Limited Access, Audit Logs, Decentralized Storage, Wallet Identity, Zero-Knowledge

**Security**: Encryption flow diagram + technical standards (AES-256, IPFS, BlockDAG)

**CTA Section**: Centered headline + primary button

**Footer**: 4-col grid (Product, Resources, Legal, Social/Newsletter)

### Dashboard

**Layout**: Sidebar (w-64) + Main Content

**Files View**:
- Header: Title + Upload button
- View toggle: Grid/List
- Sort/Filter dropdowns
- File grid/list

**Shared Files**: Same + "Shared by" + "Expires in" + Accept/Decline

**Access Logs**: Summary metrics + table + date/export controls

**Settings**: Sectioned form (Profile, Notifications, Security, Storage) + save buttons

---

## Accessibility

- All interactive elements: keyboard navigable
- Focus states: visible ring-2 treatment
- Color contrast: WCAG AA minimum
- Screen reader labels on icons
- Skip to main content link
- Tooltip delays for hover content
- Form validation: inline + summary
- Modal focus trapping

---

## Animations

**Use Sparingly** - meaningful feedback only:
- Upload progress: smooth bar animation
- Success: quick checkmark (duration-200)
- Modal entrance: fade-in + slight scale
- Loading: rotation spinner only
- **Avoid**: Parallax, scroll triggers, decorative animations

---

## Images

**Hero**: Abstract blockchain network visualization (geometric shapes, node connections) - right side, 40% width. SVG preferred.

**Features**: Heroicons/similar (48-64px SVG)

**Use Cases**: Icon-based or abstract (not photographic)

**No**: Traditional full-width hero photos

---

## Color & States

**Visual Hierarchy**: Use elevation (shadows), not just color
**Interactive States**: Default → Hover → Active → Disabled
**Error Handling**: Inline validation + clear error messages
**Truncation**: Wallet addresses always truncated with full address on hover/copy