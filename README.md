# Orbit Frontend

[![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react)](https://reactnative.dev)
[![Expo](https://img.shields.io/badge/Expo-000020?logo=expo)](https://expo.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?logo=typescript)](https://www.typescriptlang.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Mobile-first React Native application for the Orbit productivity platform, built for creative professionals on the Stellar blockchain.

## 🚀 Features

- **Deep Focus Module** - Customizable focus sessions with creative context tags
- **Work-Life Balance** - Boundary enforcement and project load visualization  
- **Healthy Habits** - Context-aware wellness nudges and energy tracking
- **Stellar Integration** - XLM rewards, achievement NFTs, and guild accountability
- **Social Authentication** - OAuth login with automatic wallet creation
- **Real-time Updates** - Live sync with backend services

## 📱 Platform Support

- **iOS** (iPhone, iPad)
- **Android** (Phones, Tablets)
- **Expo Go** for development and testing

## 📁 Project Structure

```
orbit_Frontend/
├── src/
│   ├── components/         # Reusable UI components
│   ├── screens/           # App screens/pages
│   ├── navigation/        # Navigation configuration
│   ├── services/          # API services and business logic
│   ├── store/             # Redux store and slices
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom React hooks
│   ├── types/             # TypeScript type definitions
│   ├── constants/         # App constants and configuration
│   └── assets/            # Images, fonts, etc.
├── __tests__/             # Test files
├── docs/                  # Documentation
└── e2e/                   # End-to-end tests
```

## 🛠 Technology Stack

### Core Framework
- **React Native** with **Expo SDK 50+**
- **TypeScript** for type safety
- **React Navigation 6** for navigation

### State Management
- **Redux Toolkit** for global state
- **RTK Query** for data fetching and caching
- **React Hook Form** for form state

### UI Components
- **React Native Elements** for base components
- **React Native Reanimated** for animations
- **React Native Gesture Handler** for gestures
- **React Native Vector Icons** for icons

### Blockchain & Authentication
- **Stellar SDK** for wallet operations
- **React Native OAuth** for social login
- **Expo SecureStore** for secure storage

### Development Tools
- **ESLint** + **Prettier** for code quality
- **Jest** + **React Native Testing Library** for testing
- **Detox** for E2E testing
- **Flipper** for debugging

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- npm or yarn
- Expo CLI
- Physical device or iOS Simulator/Android Emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/IoOrbit/orbit_Frontend.git
   cd orbit_Frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start development server**
   ```bash
   npm start
   # or
   yarn start
   ```

5. **Run on device/simulator**
   ```bash
   # Scan QR code with Expo Go app
   # or press 'a' for Android emulator
   # or press 'i' for iOS simulator
   ```

### Development Commands

```bash
# Start development server
npm start

# Run on Android emulator
npm run android

# Run on iOS simulator  
npm run ios

# Run tests
npm test

# Run linting
npm run lint

# Format code
npm run format

# Build for production
npm run build
```

## 🏗 Architecture

### Component Structure

```typescript
// Example component structure
interface ComponentProps {
  // Props interface
}

const Component: React.FC<ComponentProps> = ({ ...props }) => {
  // Component logic
  
  return (
    <View>
      {/* JSX */}
    </View>
  );
};

export default Component;
```

### State Management

```typescript
// Redux slice example
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface UserState {
  user: User | null;
  wallet: Wallet | null;
  loading: boolean;
}

const userSlice = createSlice({
  name: 'user',
  initialState,
  reducers: {
    setUser: (state, action: PayloadAction<User>) => {
      state.user = action.payload;
    },
    // ...other reducers
  },
});
```

### Navigation

```typescript
// Navigation structure
const TabNavigator = () => (
  <Tab.Navigator>
    <Tab.Screen name="Focus" component={FocusScreen} />
    <Tab.Screen name="Habits" component={HabitsScreen} />
    <Tab.Screen name="Wallet" component={WalletScreen} />
    <Tab.Screen name="Profile" component={ProfileScreen} />
  </Tab.Navigator>
);
```

## 🎯 Key Features Implementation

### Focus Sessions

- **Timer Management**: Customizable Pomodoro and Deep Work modes
- **Context Tags**: Design, writing, development, ideation
- **Distraction Shield**: Optional notification blocking
- **Session Journaling**: Voice/text reflections

### Wallet Integration

- **Automatic Creation**: Wallet generated on social login
- **Balance Display**: Real-time XLM balance and USD value
- **Transaction History**: Detailed transaction records
- **Reward Tracking**: Habit completion rewards

### Social Authentication

- **OAuth Providers**: Google, GitHub, Apple
- **Secure Storage**: Encrypted token storage
- **Auto-Login**: Persistent authentication
- **Account Linking**: Multiple provider support

## 🧪 Testing

### Unit Tests

```bash
# Run all tests
npm test

# Run in watch mode
npm run test:watch

# Run with coverage
npm run test:coverage
```

### E2E Tests

```bash
# Build and run E2E tests
npm run e2e

# Run on specific platform
npm run e2e:android
npm run e2e:ios
```

### Testing Guidelines

- Write tests for all components and screens
- Mock API calls in unit tests
- Use React Native Testing Library
- Test user flows in E2E tests

## 📱 Platform-Specific Considerations

### iOS

- **Permissions**: Camera, photos, notifications
- **App Store Guidelines**: Follow Apple's review guidelines
- **iOS Version**: Support iOS 14+

### Android

- **Permissions**: Camera, storage, notifications
- **Play Store Guidelines**: Follow Google's policies
- **Android Version**: Support API level 24+

## 🔒 Security

- **Secure Storage**: Use Expo SecureStore for sensitive data
- **API Security**: JWT tokens with proper expiration
- **Input Validation**: Validate all user inputs
- **Certificate Pinning**: Prevent MITM attacks

## 📊 Performance

- **Bundle Size**: Optimize imports and use lazy loading
- **Images**: Compress and optimize images
- **Animations**: Use native drivers when possible
- **Memory**: Monitor and prevent memory leaks

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Workflow

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

### Areas for Contribution

- **UI Components**: Reusable component library
- **Screens**: New screens and features
- **Animations**: Smooth transitions and micro-interactions
- **Testing**: Unit and E2E test coverage
- **Documentation**: API docs and component examples

## 📚 Resources

- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Stellar SDK](https://github.com/stellar/js-stellar-sdk)

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details.
