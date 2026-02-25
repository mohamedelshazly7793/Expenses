# Expense Tracker App - تتبع النفقات

## Overview
A mobile expense tracking application built with React Native (Expo) and Express.js backend. The app helps users track their spending against a monthly budget with an intuitive Arabic interface.

## Project Structure
```
├── client/                  # React Native Expo frontend
│   ├── App.tsx             # Root app component
│   ├── components/         # Reusable UI components
│   │   ├── BudgetCard.tsx  # Main budget display card
│   │   ├── ExpenseItem.tsx # Swipeable expense list item
│   │   ├── FAB.tsx         # Floating action button
│   │   ├── CategoryPicker.tsx # Category selection chips
│   │   ├── PieChart.tsx    # Statistics pie chart
│   │   ├── Input.tsx       # Styled text input
│   │   ├── SettingsItem.tsx # Settings row item
│   │   └── EmptyState.tsx  # Empty state with illustration
│   ├── screens/            # App screens
│   │   ├── HomeScreen.tsx  # Main dashboard
│   │   ├── AddExpenseScreen.tsx # Add/edit expense modal
│   │   ├── StatisticsScreen.tsx # Charts and analytics
│   │   ├── SettingsScreen.tsx   # App settings
│   │   └── EditBudgetScreen.tsx # Budget editing modal
│   ├── navigation/         # React Navigation setup
│   ├── constants/theme.ts  # Colors, spacing, typography
│   ├── types/expense.ts    # TypeScript interfaces
│   └── lib/storage.ts      # AsyncStorage utilities
├── server/                 # Express.js backend
└── assets/images/          # App icons and illustrations
```

## Key Features
- **Budget tracking**: Set monthly budget, view remaining balance
- **Expense management**: Add, edit, delete expenses with swipe gestures
- **Categories**: Food, Transport, Shopping, Bills, Other
- **Statistics**: Pie chart showing expense distribution
- **Local storage**: All data persisted with AsyncStorage
- **RTL Support**: Full Arabic interface with right-to-left layout

## Design System
- **Colors**: Dark grey background (#121212) with orange accents (#FF9800)
- **Typography**: System fonts with Arabic support
- **Animations**: React Native Reanimated for smooth transitions
- **Haptics**: Tactile feedback on interactions

## Running the App
- Frontend: `npm run expo:dev` (port 8081)
- Backend: `npm run server:dev` (port 5000)

## Tech Stack
- React Native with Expo
- React Navigation 7
- AsyncStorage for persistence
- React Native Reanimated for animations
- Expo Haptics for feedback
