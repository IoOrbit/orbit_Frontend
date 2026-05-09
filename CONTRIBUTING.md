# Contributing to Orbit Frontend

Thank you for your interest in contributing to the Orbit frontend! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ with npm or yarn
- Expo CLI (`npm install -g @expo/cli`)
- Physical iOS/Android device or simulator/emulator
- Git

### Development Setup

1. **Fork and Clone**
   ```bash
   git clone https://github.com/YOUR_USERNAME/orbit_Frontend.git
   cd orbit_Frontend
   git remote add upstream https://github.com/IoOrbit/orbit_Frontend.git
   ```

2. **Install Dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set Up Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your development configuration
   ```

4. **Start Development Server**
   ```bash
   npm start
   ```

5. **Run on Device/Simulator**
   ```bash
   # Press 'a' for Android emulator
   # Press 'i' for iOS simulator
   # Scan QR code with Expo Go app
   ```

## 🏗 Architecture Overview

The frontend follows a component-based architecture:

```
src/
├── components/         # Reusable UI components
│   ├── common/        # Generic components
│   ├── forms/         # Form components
│   └── charts/        # Chart components
├── screens/           # App screens/pages
├── navigation/        # Navigation configuration
├── services/          # API services and business logic
├── store/             # Redux store and slices
├── hooks/             # Custom React hooks
├── utils/             # Utility functions
├── types/             # TypeScript type definitions
└── constants/         # App constants and configuration
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run in watch mode
npm run test:watch

# Run with coverage
npm run test:coverage

# Run E2E tests
npm run e2e
```

### Testing Guidelines

- Write tests for all components and screens
- Use React Native Testing Library
- Mock API calls in unit tests
- Test user flows in E2E tests

### Component Testing Example

```typescript
import React from 'react';
import { render, fireEvent } from '@testing-library/react-native';
import { Provider } from 'react-redux';
import { store } from '../store';
import FocusTimer from '../components/FocusTimer';

describe('FocusTimer', () => {
  it('should start timer when start button is pressed', () => {
    const { getByText } = render(
      <Provider store={store}>
        <FocusTimer />
      </Provider>
    );
    
    const startButton = getByText('Start');
    fireEvent.press(startButton);
    
    expect(getByText('25:00')).toBeTruthy();
  });
});
```

## 📝 Code Style

We use the following tools for code quality:

- **Formatting**: Prettier
- **Linting**: ESLint with TypeScript rules
- **Type Checking**: TypeScript compiler

Run all checks before submitting:

```bash
npm run lint
npm run format
npm run type-check
```

### Component Guidelines

```typescript
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Button } from 'react-native-elements';

interface ComponentProps {
  title: string;
  onPress: () => void;
  disabled?: boolean;
}

const Component: React.FC<ComponentProps> = ({
  title,
  onPress,
  disabled = false,
}) => {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
      <Button
        title="Action"
        onPress={onPress}
        disabled={disabled}
      />
    </View>
  );
};

const styles = StyleSheet.create({
  container: {
    padding: 16,
    backgroundColor: '#fff',
  },
  title: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 12,
  },
});

export default Component;
```

## 🔄 Development Workflow

### 1. Create Branch

```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/your-bug-fix
```

### 2. Make Changes

- Follow the existing code style
- Add tests for new functionality
- Update documentation
- Use TypeScript for type safety

### 3. Test Your Changes

```bash
npm test
npm run lint
npm run type-check
```

### 4. Commit

```bash
git add .
git commit -m "feat: add your feature description"
```

Follow [Conventional Commits](https://www.conventionalcommits.org/) format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation
- `style:` for formatting
- `refactor:` for refactoring
- `test:` for adding tests

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

Create a Pull Request with:
- Clear title and description
- Link to relevant issues
- Testing instructions
- Screenshots if applicable

## 🎯 Areas for Contribution

### High Priority

- **Core Features**: Focus timer, habit tracking, wallet integration
- **UI Components**: Reusable component library
- **Navigation**: Screen navigation and routing
- **State Management**: Redux store and slices

### Medium Priority

- **Animations**: Smooth transitions and micro-interactions
- **Testing**: Unit and E2E test coverage
- **Performance**: Optimization and bundle size reduction
- **Accessibility**: Screen reader support and accessibility features

### Low Priority

- **Documentation**: Component examples and API docs
- **Tooling**: Development scripts and utilities
- **Internationalization**: Multi-language support
- **Theming**: Dark mode and custom themes

## 🎨 UI/UX Guidelines

### Design System

- **Colors**: Use defined color palette
- **Typography**: Follow typography scale
- **Spacing**: Use consistent spacing values
- **Components**: Use existing components when possible

### Accessibility

- **Screen Reader**: Add accessibility labels
- **Contrast**: Ensure proper color contrast
- **Touch Targets**: Minimum 44x44 points
- **Keyboard**: Support keyboard navigation

## 📱 Platform-Specific Guidelines

### iOS

- **Human Interface Guidelines**: Follow Apple's guidelines
- **Permissions**: Request permissions appropriately
- **Safe Areas**: Use SafeAreaView
- **Gestures**: Use standard iOS gestures

### Android

- **Material Design**: Follow Material Design principles
- **Permissions**: Request permissions at runtime
- **Navigation**: Use standard Android navigation patterns
- **Back Button**: Handle back button properly

## 🐛 Bug Reports

When reporting bugs, please include:

- **Environment**: OS version, app version, device type
- **Steps to Reproduce**: Detailed reproduction steps
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Error Messages**: Full error logs
- **Screenshots**: Screenshots or screen recordings

## 💡 Feature Requests

For feature requests:

- **Problem**: What problem does this solve?
- **Solution**: How should it work?
- **User Stories**: Who benefits and how?
- **Design**: Any design considerations
- **Additional Context**: Background information

## 🔒 Security

If you find a security vulnerability:

1. **DO NOT** open a public issue
2. Email us at security@orbit-app.io
3. Include details about the vulnerability
4. We'll respond within 48 hours

## 📚 Resources

- [React Native Documentation](https://reactnative.dev/)
- [Expo Documentation](https://docs.expo.dev/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/)

## 🤝 Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## 📄 License

By contributing, you agree that your contributions will be licensed under MIT License.

## 🆘 Getting Help

- **Discord**: [Join our community](https://discord.gg/orbit)
- **GitHub Issues**: [Open an issue](https://github.com/IoOrbit/orbit_Frontend/issues)
- **Documentation**: [Component Docs](https://docs.orbit-app.io/frontend)

---

Happy coding! 🚀
