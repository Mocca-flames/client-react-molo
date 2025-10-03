# Molo Client App - React Native/Expo Development TODO

## Architecture Overview
**Stack:** React Native with Expo, Zustand for state management, Firebase Auth, Google Maps, WebSocket for real-time updates

---

## 🚀 TOP PRIORITY: Automatic Updates System
### Expo Updates Integration
- [ ] Install and configure `expo-updates` package
- [ ] Set up EAS Update in app.json/app.config.js
  - [ ] Configure update channels (production, staging)
  - [ ] Set update check behavior (ON_LOAD, ON_ERROR_RECOVERY)
  - [ ] Define update fallback behavior
- [ ] Create EAS project and link to app
- [ ] Configure runtime version policy (SDK-based or custom)

### Update Management Service
- [ ] Build update checker service in `/src/services/updates`
  - [ ] Implement automatic check on app launch
  - [ ] Add manual check trigger function
  - [ ] Handle update availability detection
  - [ ] Implement download and reload logic
- [ ] Create update state management in Zustand
  - [ ] Track update availability
  - [ ] Monitor download progress
  - [ ] Store last check timestamp
  - [ ] Manage update preferences

### Update UI Components
- [ ] Build update notification modal/banner
  - [ ] Display update availability message
  - [ ] Show download progress indicator
  - [ ] Add "Update Now" and "Later" options
  - [ ] Create mandatory vs optional update flows
- [ ] Design update splash screen for installation
- [ ] Add update status to app settings screen
- [ ] Implement "Check for Updates" manual button

### Update Strategy Implementation
- [ ] Define update frequency (check on app open, daily, etc.)
- [ ] Implement mandatory update enforcement for critical versions
  - [ ] Block app usage until update installed
  - [ ] Show blocking UI for critical updates
- [ ] Create optional update flow with dismissal
- [ ] Add background update checks (when app is in foreground)
- [ ] Implement rollback mechanism for failed updates

### Firebase Remote Config for Updates
- [ ] Set up Firebase Remote Config integration
- [ ] Create config parameters:
  - [ ] `minimum_app_version` - force update threshold
  - [ ] `latest_version` - current version info
  - [ ] `update_message` - custom update prompt text
  - [ ] `force_update` - boolean flag for mandatory updates
  - [ ] `update_url` - Play Store link for native updates
- [ ] Build version comparison logic
- [ ] Implement config-driven update prompts

### Update Monitoring & Analytics
- [ ] Track update check events
- [ ] Monitor update success/failure rates
- [ ] Log update download times
- [ ] Track user update acceptance vs dismissal
- [ ] Set up alerts for update failures

### Testing & Deployment
- [ ] Test OTA updates in development
- [ ] Verify update flow on different network conditions
- [ ] Test mandatory vs optional update paths
- [ ] Validate rollback scenarios
- [ ] Create update deployment checklist
- [ ] Document EAS Update publishing workflow

---

## Foundation & Infrastructure Setup
### Core Setup
- [ ] Initialize Expo project with TypeScript configuration
- [ ] Set up modular folder structure
  - [ ] Create `/src/components` for reusable UI components
  - [ ] Create `/src/screens` for page-level components
  - [ ] Create `/src/services` for API, Firebase, WebSocket, **Updates**
  - [ ] Create `/src/stores` for Zustand stores
  - [ ] Create `/src/models` for TypeScript interfaces
  - [ ] Create `/src/utils` for helpers and constants
  - [ ] Create `/src/navigation` for React Navigation setup
  - [ ] Create `/src/hooks` for custom hooks

### Authentication Module
- [ ] Create Firebase initialization service
- [ ] Build Firebase Auth service wrapper
  - [ ] Implement email/password authentication
  - [ ] Implement Google Sign-In
- [ ] Set up Zustand auth store
  - [ ] Manage user state
  - [ ] Handle tokens
  - [ ] Track auth status
- [ ] Create Login screen with form validation
- [ ] Create Register screen with form validation
- [ ] Integrate Google Sign-In for Android
- [ ] Implement backend registration flow (`POST /api/auth/register` with firebase_uid)
- [ ] Implement client profile creation (`POST /api/auth/client-profile`)
- [ ] Set up secure token storage using Expo SecureStore
- [ ] Implement auth navigation guards

### Configuration Service
- [ ] Create Firestore config fetcher for baseUrl and API keys
- [ ] Build environment manager with fallback values
- [ ] Set up dynamic configuration store
- [ ] **Integrate Firebase Remote Config for update management**

---

## Core API Layer & State Architecture
### API Service Layer
- [ ] Set up Axios client with interceptors
  - [ ] Add auth headers
  - [ ] Implement error handling
- [ ] Define request/response type definitions
- [ ] Create API endpoint mappings matching backend docs
- [ ] Implement token refresh mechanism
- [ ] Add error boundary wrapper
- [ ] Implement request retry logic with exponential backoff

### Zustand Store Architecture
- [ ] Create user store (profile, preferences)
- [ ] Create order store (create, list, details, status)
- [ ] Create location store (search results, selected locations)
- [ ] Create config store (dynamic settings)
- [ ] Create UI store (loading states, modals, errors)
- [ ] **Create update store (update status, availability, progress)**

### Data Models
- [ ] Define TypeScript interfaces for all API responses
- [ ] Create model validation utilities
- [ ] Build data transformation helpers
- [ ] **Define update state and version comparison models**

---

## Location Services & Map Integration
### Google Places Integration
- [ ] Build address search component with debouncing
- [ ] Implement place autocomplete with South Africa bias
- [ ] Add place details fetching
- [ ] Create recent searches cache in Zustand

### Map Components
- [ ] Integrate Google Maps view component
- [ ] Create custom markers for pickup/dropoff
- [ ] Add map controls (zoom, center, user location)
- [ ] Build location picker modal
- [ ] Implement reverse geocoding for coordinate selection

### Location Management
- [ ] Create location permission handler
- [ ] Build current location service
- [ ] Add location validation utilities
- [ ] Create distance calculation helpers

---

## Order Creation Flow
### Order Creation UI
- [ ] Build service selection screen
- [ ] Create multi-step order form
  - [ ] Location selection (pickup/dropoff)
  - [ ] Service type selection
  - [ ] Item details input
  - [ ] Special instructions field
  - [ ] Order summary view
- [ ] Integrate cost estimation (`POST /api/delivery/estimate`)
- [ ] Implement form validation and error states

### Order Management
- [ ] Integrate order creation API
- [ ] Set up order state management in Zustand
- [ ] Create order history screen
- [ ] Build order details view
- [ ] Add recent orders quick-repeat feature

---

## Payment Integration
### Payment WebView
- [ ] Create in-app WebView component for payment gateway
- [ ] Build payment URL handler from backend
- [ ] Add WebView navigation controls
- [ ] Implement payment status callbacks

### Payment State Management
- [ ] Set up payment status polling (`GET /api/orders/{id}/verify-payment`)
- [ ] Create payment state machine (pending → processing → success/failed)
- [ ] Add payment history tracking
- [ ] Build error recovery flows

### UI Components
- [ ] Create payment status display
- [ ] Build loading/processing screens
- [ ] Add success/failure feedback
- [ ] Implement retry payment option

---

## Real-time Tracking System
### WebSocket Service
- [ ] Build WebSocket connection manager
- [ ] Implement reconnection logic with backoff
- [ ] Create message type handlers
- [ ] Add connection state management

### Tracking Integration
- [ ] Implement tracking session initiation (`POST /api/orders/{id}/track`)
- [ ] Build WebSocket URL builder with session ID
- [ ] Create message parsing for driver location and status
- [ ] Integrate Zustand for real-time updates

### Live Tracking UI
- [ ] Create tracking screen with live map
- [ ] Add driver marker with smooth animations
- [ ] Implement route polyline rendering
- [ ] Build status updates display
- [ ] Add ETA calculations
- [ ] Create order status timeline

---

## User Experience Enhancement
### Navigation & Flow
- [ ] Set up bottom tab navigation (Home, Orders, Profile)
- [ ] Configure deep linking for order tracking
- [ ] Implement back navigation handling
- [ ] Add screen transition animations
- [ ] **Add update check on app resume/foreground**

### Profile & Settings
- [ ] Create user profile screen
- [ ] Add profile update functionality
- [ ] Build order history with filters
- [ ] Implement saved addresses management
- [ ] Create app settings (notifications placeholder)
- [ ] **Add "Check for Updates" option in settings**
- [ ] **Display current app version and build number**

### UI Polish
- [ ] Implement consistent theming system
- [ ] Add loading states and skeletons
- [ ] Create empty states illustrations
- [ ] Set up error boundaries with fallbacks
- [ ] Add pull-to-refresh on lists

---

## Order Management Features
### Order Operations
- [ ] Implement order cancellation flow (`PATCH /api/orders/{id}/cancel`)
- [ ] Handle order status updates
- [ ] Create order receipt/invoice display
- [ ] Add share order details functionality

### Driver Communication
- [ ] Set up driver location polling for active orders
- [ ] Create driver details display
- [ ] Build order timeline visualization

---

## Optimization & Error Handling
### Performance Optimization
- [ ] Implement component memoization
- [ ] Add lazy loading for screens
- [ ] Optimize images
- [ ] Set up API response caching
- [ ] Add debouncing for search inputs
- [ ] Tune map performance
- [ ] **Optimize update bundle size**

### Error Handling
- [ ] Set up global error boundary
- [ ] Implement network error recovery
- [ ] Add offline detection (exit app gracefully)
- [ ] Create user-friendly error messages
- [ ] Configure crash reporting setup (Sentry placeholder)
- [ ] **Add update failure recovery and rollback**

### Android Optimization
- [ ] Configure Android-specific settings
- [ ] Improve permission handling
- [ ] Define back button behavior
- [ ] Optimize keyboard handling
- [ ] **Test OTA updates on various Android versions**

---

## Pre-Launch Preparation
### Testing & Quality
- [ ] Set up component testing
- [ ] Test critical flows
- [ ] Create device testing matrix
- [ ] Profile performance
- [ ] Check for memory leaks
- [ ] **Test complete update flow end-to-end**
- [ ] **Verify update rollback mechanisms**

### Build Configuration
- [ ] Configure production environment
- [ ] Optimize build settings
- [ ] Set up app signing
- [ ] Configure release channels
- [ ] Implement version management
- [ ] **Set up EAS Build for updates**
- [ ] **Configure update channels (production, staging, beta)**
- [ ] **Define version numbering strategy**

### Documentation
- [ ] Write API integration documentation
- [ ] Document component library
- [ ] Create deployment guide
- [ ] Write environment setup guide
- [ ] **Document OTA update publishing workflow**
- [ ] **Create update rollback procedures**
- [ ] **Write version management guidelines**

---

## Technical Decisions Rationale

### State Management: Zustand
- Simpler than Redux, perfect for React Native
- TypeScript support out of the box
- Minimal boilerplate
- Easy async actions
- Devtools support

### Real-time: WebSocket (native)
- Direct WebSocket implementation
- No additional dependencies
- Full control over reconnection logic
- Lightweight for mobile

### Updates: Expo Updates + Firebase Remote Config
- **Expo Updates provides instant OTA updates without app store delays**
- **No code-push complexity, native Expo integration**
- **Firebase Remote Config enables feature flags and version enforcement**
- **Supports partial rollouts and A/B testing**
- **Rollback capability for failed updates**
- **Works seamlessly with EAS Build and Submit**

### Component Architecture
- Atomic design principles
- Shared component library
- Consistent prop interfaces
- Composition over inheritance

### Data Flow
- Unidirectional data flow
- Single source of truth in Zustand
- API responses normalized in stores
- Computed values via selectors

---

## Update Strategy Details

### When Updates Are Checked
1. **App Launch** - Primary check on every cold start
2. **App Resume** - Check when app returns to foreground after 1+ hours
3. **Manual Trigger** - User initiates from settings
4. **Background Interval** - Periodic checks while app is active (every 6 hours)

### Update Types
- **Critical/Mandatory**: Blocks app usage until installed (security, breaking changes)
- **Standard**: Prompts user with option to postpone (feature updates)
- **Silent**: Downloads in background, applies on next restart (minor fixes)

### Version Enforcement Flow
```
1. Check Firebase Remote Config for minimum_app_version
2. Compare with current app version
3. If below minimum → Show mandatory update blocking UI
4. If update available but not mandatory → Show dismissible prompt
5. Download update via expo-updates
6. Apply update and reload app
```

---

## Notes
- **PRIORITY: Complete update system before any feature development**
- Each TODO item should be completed and tested before moving to the next
- Maintain clean, modular code throughout development
- Focus on extensibility for features beyond MVP
- Regular code reviews at major milestone completions
- Keep architecture decisions documented as implementation progresses
- **Test OTA updates thoroughly in staging before production rollout**
- **Maintain update changelog for user transparency**