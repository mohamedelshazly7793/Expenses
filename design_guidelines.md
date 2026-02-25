# Expense Tracker App - Design Guidelines

## Brand Identity
**Purpose**: Android expense tracking app to help users monitor spending against monthly budget.

**Aesthetic Direction**: Bold/Striking - High contrast dark theme with vibrant orange accents. Think minimal finance dashboard meets modern material design. The memorable element is the dramatic orange-on-dark color scheme that makes numbers pop.

## Navigation Architecture
**Root Navigation**: Tab Navigation (3 tabs)
- **Home** (Main screen) - Expense tracking and balance overview
- **Statistics** - Charts and reports
- **Settings** - Budget configuration and backup

**Core Action**: Floating Action Button (FAB) for adding expenses - always visible, orange, positioned bottom-right.

## Screen Specifications

### 1. Home Screen
**Purpose**: Quick view of budget status and recent expenses

**Layout**:
- Header: Transparent with app title, no buttons
- Main content: Scrollable (ScrollView)
- Top inset: headerHeight + Spacing.xl
- Bottom inset: tabBarHeight + Spacing.xl

**Components**:
1. **Budget Status Card** (top of screen):
   - Large display showing: Monthly Budget - Total Expenses = Remaining Balance
   - Progress bar showing budget consumption
   - Background: Surface color with subtle elevation
   
2. **Quick Stats Row**:
   - Total Expenses for current month
   - Number of transactions
   - Horizontal layout, equal width cards

3. **Recent Expenses List**:
   - FlatList of last 10 transactions
   - Each item shows: item name, category icon, price, date
   - Swipe left: Delete (red background)
   - Swipe right: Edit (orange background)
   - Sorted newest to oldest

**Empty State**: Show illustration (empty-expenses.png) with message "لا توجد نفقات بعد" (No expenses yet)

### 2. Add Expense Screen (Modal)
**Purpose**: Quick expense entry

**Layout**:
- Full-screen modal with dark background
- Header: Close button (left), "إضافة نفقة" title, Save button (right, orange)
- Main content: Scrollable form
- Bottom inset: insets.bottom + Spacing.xl

**Form Fields**:
1. Item name text input
2. Price numeric input (opens number keyboard)
3. Category picker (horizontal scrollable chips: Food, Transport, Shopping, Bills, Other)
4. Date picker (defaults to today)

**Buttons**: Save and Cancel in header

### 3. Statistics Screen
**Purpose**: Visual spending analysis

**Layout**:
- Header: Transparent, "الإحصائيات" title, date range picker (right button)
- Main content: Scrollable
- Top inset: headerHeight + Spacing.xl
- Bottom inset: tabBarHeight + Spacing.xl

**Components**:
1. **Pie Chart Card**:
   - Donut chart showing expense distribution by category
   - Legend below chart with category names and percentages
   - Orange gradient for slices

2. **Monthly Summary Card**:
   - Bar chart showing daily/weekly spending
   - Total for selected period

3. **Category Breakdown List**:
   - Each category with spent amount and percentage

**Empty State**: Show illustration (empty-stats.png) with message "أضف نفقات لرؤية الإحصائيات"

### 4. Settings Screen
**Purpose**: App configuration

**Layout**:
- Header: Default navigation header, "الإعدادات" title
- Main content: Scrollable list
- Top inset: Spacing.xl
- Bottom inset: tabBarHeight + Spacing.xl

**Settings Sections**:
1. **Budget**:
   - Set monthly budget (numeric input)
   - Currency selection

2. **Notifications**:
   - Toggle for budget alerts (80%, 90%, 100%)

3. **Data Management**:
   - Export Data (PDF/Excel options)
   - Backup Data
   - Restore Data

4. **Profile** (No Auth):
   - Avatar (display only, show default avatar)
   - Display name
   - App version

## Color Palette
```
Primary (Orange): #FF9800
Primary Dark: #F57C00
Secondary (Orange): #FF5722
Background: #121212
Surface: #1E1E1E
Surface Elevated: #2C2C2C
Text Primary: #FFFFFF
Text Secondary: #B0B0B0
Error: #CF6679
Success: #4CAF50
Divider: #373737
```

## Typography
**Font**: System default (Roboto for Android)
```
Heading 1: Bold, 32sp
Heading 2: Bold, 24sp
Heading 3: SemiBold, 20sp
Body: Regular, 16sp
Caption: Regular, 14sp
Button: SemiBold, 16sp
```

## Visual Design
- FAB: Orange (#FF9800), shadow specs: offset(0,2), opacity 0.10, radius 2
- Cards: Surface color with 4dp elevation
- Interactive feedback: Orange ripple effect on press
- Icons: Material Design icons, white or orange
- Animations: Smooth fade-in for list items, scale animation on FAB press

## Assets to Generate

1. **icon.png** - App icon with currency symbol in orange on dark circle background
   - WHERE USED: Device home screen

2. **splash-icon.png** - Simplified version of app icon for splash screen
   - WHERE USED: App launch screen

3. **empty-expenses.png** - Illustration of empty wallet or piggy bank in orange/grey tones
   - WHERE USED: Home screen when no expenses exist

4. **empty-stats.png** - Illustration of empty chart or graph in orange/grey
   - WHERE USED: Statistics screen when no data available

5. **default-avatar.png** - Simple user avatar silhouette
   - WHERE USED: Settings > Profile section

6. **category-icons** - 5 simple icons: Food (fork-knife), Transport (car), Shopping (bag), Bills (document), Other (dots)
   - WHERE USED: Expense list items and category picker

## Notifications
- Budget Alert at 80%: "تنبيه: استخدمت 80% من ميزانيتك"
- Budget Alert at 90%: "تحذير: استخدمت 90% من ميزانيتك"
- Budget Alert at 100%: "تجاوزت الميزانية الشهرية!"