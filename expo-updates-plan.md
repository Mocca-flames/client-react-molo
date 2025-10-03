# Expo Updates Integration Implementation Plan

## Overview
This document outlines the detailed implementation plan for integrating Expo Updates with Firebase Remote Config for the Molo Client App. The implementation will follow the todo list created, providing a step-by-step guide for setting up automatic OTA (Over-The-Air) updates.

## Current Project State
- **Framework**: React Native with Expo (~54.0.12)
- **Navigation**: Expo Router with file-based routing
- **State Management**: Currently using React state, will implement Zustand
- **Project Structure**: Basic Expo Router setup with tabs navigation
- **EAS Account**: Available and ready to use
- **Firebase**: Will be integrated for Remote Config

## Detailed Implementation Steps

### 1. Install and Configure expo-updates Package

**Objective**: Add the expo-updates package to enable OTA updates.

**Steps**:
1. Install the expo-updates package:
   ```bash
   npm install expo-updates
   ```

2. Verify the package is added to package.json dependencies

3. Configure the plugin in app.json:
   ```json
   {
     "expo": {
       "plugins": [
         "expo-router",
         "expo-updates"
         // ... other plugins
       ]
     }
   }
   ```

**Expected Outcome**: The expo-updates package is installed and configured in the project.

### 2. Set up EAS Update Configuration in app.json

**Objective**: Configure EAS Update settings in the app configuration.

**Steps**:
1. Add updates configuration to app.json:
   ```json
   {
     "expo": {
       "updates": {
         "url": "https://u.expo.dev/your-project-id",
         "enabled": true,
         "checkAutomatically": "ON_LOAD",
         "fallbackToCacheTimeout": 0,
         "runtimeVersion": "1.0.0"
       }
     }
   }
   ```

2. Configure update channels (production, staging):
   ```json
   {
     "expo": {
       "updates": {
         // ... existing config
         "channels": [
           "production",
           "staging"
         ]
       }
     }
   }
   ```

3. Set update check behavior (ON_LOAD, ON_ERROR_RECOVERY)

4. Define update fallback behavior

**Expected Outcome**: EAS Update is configured in app.json with proper channels and behavior settings.

### 3. Create EAS Project and Link to App

**Objective**: Set up EAS project and link it to the current app.

**Steps**:
1. Initialize EAS project:
   ```bash
   npx eas init
   ```

2. Follow prompts to link the project to your EAS account

3. Configure EAS build settings:
   ```bash
   npx eas build:configure
   ```

4. Update app.json with the generated project ID

**Expected Outcome**: The app is linked to an EAS project with proper build configuration.

### 4. Configure Runtime Version Policy

**Objective**: Define how runtime versions are handled for updates.

**Steps**:
1. Choose between SDK-based or custom runtime version policy

2. Implement the chosen policy in app.json:
   ```json
   {
     "expo": {
       "runtimeVersion": {
         "policy": "sdkVersion"
         // or for custom:
         // "policy": "appVersion"
       }
     }
   }
   ```

3. Document the versioning strategy for future updates

**Expected Outcome**: Runtime version policy is configured and documented.

### 5. Install and Set up Firebase Remote Config

**Objective**: Integrate Firebase Remote Config for update management.

**Steps**:
1. Install Firebase packages:
   ```bash
   npm install @react-native-firebase/app @react-native-firebase/remote-config
   ```

2. Set up Firebase project in Firebase Console

3. Add Firebase configuration files to the project

4. Initialize Firebase in the app:
   ```typescript
   // In app/_layout.tsx or a dedicated initialization file
   import firebase from '@react-native-firebase/app';
   import remoteConfig from '@react-native-firebase/remote-config';
   
   // Initialize Firebase
   if (!firebase.apps.length) {
     firebase.initializeApp(firebaseConfig);
   }
   ```

5. Configure Remote Config parameters:
   ```typescript
   // Set up Remote Config
   const remoteConfigInstance = remoteConfig();
   await remoteConfigInstance.setConfigSettings({
     minimumFetchIntervalMillis: 3600000, // 1 hour
   });
   
   // Set default values
   await remoteConfigInstance.setDefaults({
     minimum_app_version: '1.0.0',
     latest_version: '1.0.0',
     update_message: 'A new update is available!',
     force_update: false,
     update_url: 'https://play.google.com/store/apps/details?id=com.yourapp.id',
   });
   ```

**Expected Outcome**: Firebase Remote Config is set up with default parameters for update management.

### 6. Create Update Service in /src/services/updates

**Objective**: Build a service to handle update checking and management.

**Steps**:
1. Create directory structure:
   ```
   src/
   └── services/
       └── updates/
           ├── index.ts
           ├── types.ts
           └── utils.ts
   ```

2. Implement update service:
   ```typescript
   // src/services/updates/index.ts
   import * as Updates from 'expo-updates';
   import remoteConfig from '@react-native-firebase/remote-config';
   import { Platform } from 'react-native';
   
   export interface UpdateInfo {
     isAvailable: boolean;
     isMandatory: boolean;
     version: string;
     message: string;
     downloadProgress?: number;
   }
   
   export class UpdateService {
     static async checkForUpdates(): Promise<UpdateInfo> {
       try {
         // Fetch remote config values
         await remoteConfig().fetchAndActivate();
         
         const minVersion = remoteConfig().getValue('minimum_app_version').asString();
         const latestVersion = remoteConfig().getValue('latest_version').asString();
         const forceUpdate = remoteConfig().getValue('force_update').asBoolean();
         const updateMessage = remoteConfig().getValue('update_message').asString();
         
         // Check for expo updates
         const update = await Updates.checkForUpdateAsync();
         
         return {
           isAvailable: update.isAvailable,
           isMandatory: forceUpdate || this.isVersionBelowCurrent(minVersion),
           version: latestVersion,
           message: updateMessage,
         };
       } catch (error) {
         console.error('Error checking for updates:', error);
         return {
           isAvailable: false,
           isMandatory: false,
           version: '',
           message: '',
         };
       }
     }
     
     static async fetchUpdate(): Promise<void> {
       try {
         const update = await Updates.fetchUpdateAsync();
         if (update.isNew) {
           await Updates.reloadAsync();
         }
       } catch (error) {
         console.error('Error fetching update:', error);
         throw error;
       }
     }
     
     static isVersionBelowCurrent(minVersion: string): boolean {
       // Implement version comparison logic
       const currentVersion = Updates.runtimeVersion;
       return this.compareVersions(currentVersion, minVersion) < 0;
     }
     
     static compareVersions(v1: string, v2: string): number {
       // Implement semantic version comparison
       const v1Parts = v1.split('.').map(Number);
       const v2Parts = v2.split('.').map(Number);
       
       for (let i = 0; i < Math.max(v1Parts.length, v2Parts.length); i++) {
         const v1Part = v1Parts[i] || 0;
         const v2Part = v2Parts[i] || 0;
         
         if (v1Part > v2Part) return 1;
         if (v1Part < v2Part) return -1;
       }
       
       return 0;
     }
   }
   ```

3. Create utility functions for version comparison and update handling

**Expected Outcome**: A complete update service is implemented with methods for checking, fetching, and managing updates.

### 7. Create Zustand Store for Update State Management

**Objective**: Implement state management for update-related data.

**Steps**:
1. Install Zustand:
   ```bash
   npm install zustand
   ```

2. Create update store:
   ```typescript
   // src/stores/updateStore.ts
   import { create } from 'zustand';
   import { persist } from 'zustand/middleware';
   import { UpdateInfo } from '@/services/updates';
   
   interface UpdateState {
     updateInfo: UpdateInfo | null;
     lastCheckTimestamp: number | null;
     isChecking: boolean;
     isDownloading: boolean;
     downloadProgress: number;
     updatePreferences: {
       autoCheck: boolean;
       checkInterval: number; // in hours
       allowBackgroundUpdates: boolean;
     };
     
     // Actions
     setUpdateInfo: (info: UpdateInfo | null) => void;
     setLastCheckTimestamp: (timestamp: number) => void;
     setIsChecking: (checking: boolean) => void;
     setIsDownloading: (downloading: boolean) => void;
     setDownloadProgress: (progress: number) => void;
     setUpdatePreferences: (preferences: Partial<UpdateState['updatePreferences']>) => void;
     reset: () => void;
   }
   
   const initialState = {
     updateInfo: null,
     lastCheckTimestamp: null,
     isChecking: false,
     isDownloading: false,
     downloadProgress: 0,
     updatePreferences: {
       autoCheck: true,
       checkInterval: 24, // 24 hours
       allowBackgroundUpdates: true,
     },
   };
   
   export const useUpdateStore = create<UpdateState>()(
     persist(
       (set, get) => ({
         ...initialState,
         
         setUpdateInfo: (info) => set({ updateInfo: info }),
         
         setLastCheckTimestamp: (timestamp) => set({ lastCheckTimestamp: timestamp }),
         
         setIsChecking: (checking) => set({ isChecking: checking }),
         
         setIsDownloading: (downloading) => set({ isDownloading: downloading }),
         
         setDownloadProgress: (progress) => set({ downloadProgress: progress }),
         
         setUpdatePreferences: (preferences) => 
           set((state) => ({
             updatePreferences: { ...state.updatePreferences, ...preferences }
           })),
         
         reset: () => set(initialState),
       }),
       {
         name: 'update-storage',
         partialize: (state) => ({
           updatePreferences: state.updatePreferences,
           lastCheckTimestamp: state.lastCheckTimestamp,
         }),
       }
     )
   );
   ```

**Expected Outcome**: Zustand store is created for managing update-related state with persistence.

### 8. Build Update Notification UI Components

**Objective**: Create UI components for update notifications and progress.

**Steps**:
1. Create directory structure:
   ```
   src/
   └── components/
       └── updates/
           ├── UpdateModal.tsx
           ├── UpdateBanner.tsx
           ├── UpdateProgress.tsx
           └── index.ts
   ```

2. Implement update modal:
   ```typescript
   // src/components/updates/UpdateModal.tsx
   import React from 'react';
   import { Modal, View, Text, StyleSheet, TouchableOpacity, ActivityIndicator } from 'react-native';
   import { useUpdateStore } from '@/stores/updateStore';
   import { UpdateService } from '@/services/updates';
   import { ThemedText } from '@/components/themed-text';
   import { ThemedView } from '@/components/themed-view';
   
   interface UpdateModalProps {
     visible: boolean;
     onClose: () => void;
   }
   
   export const UpdateModal: React.FC<UpdateModalProps> = ({ visible, onClose }) => {
     const { updateInfo, isDownloading, downloadProgress, setIsDownloading, setDownloadProgress } = useUpdateStore();
     
     const handleUpdateNow = async () => {
       if (!updateInfo) return;
       
       try {
         setIsDownloading(true);
         setDownloadProgress(0);
         
         // Simulate progress updates
         const progressInterval = setInterval(() => {
           setDownloadProgress((prev) => {
             if (prev >= 90) {
               clearInterval(progressInterval);
               return prev;
             }
             return prev + 10;
           });
         }, 200);
         
         await UpdateService.fetchUpdate();
         clearInterval(progressInterval);
         setDownloadProgress(100);
       } catch (error) {
         console.error('Error updating:', error);
         setIsDownloading(false);
       }
     };
     
     if (!updateInfo) return null;
     
     return (
       <Modal visible={visible} animationType="slide" transparent>
         <ThemedView style={styles.modalContainer}>
           <ThemedView style={styles.modalContent}>
             <ThemedText type="title" style={styles.title}>
               {updateInfo.isMandatory ? 'Mandatory Update' : 'Update Available'}
             </ThemedText>
             
             <ThemedText style={styles.message}>
               {updateInfo.message}
             </ThemedText>
             
             <ThemedText style={styles.version}>
               Version {updateInfo.version}
             </ThemedText>
             
             {isDownloading && (
               <View style={styles.progressContainer}>
                 <ActivityIndicator size="large" />
                 <ThemedText style={styles.progressText}>
                   Downloading... {downloadProgress}%
                 </ThemedText>
               </View>
             )}
             
             <View style={styles.buttonContainer}>
               {!updateInfo.isMandatory && !isDownloading && (
                 <TouchableOpacity style={[styles.button, styles.secondaryButton]} onPress={onClose}>
                   <ThemedText style={styles.secondaryButtonText}>Later</ThemedText>
                 </TouchableOpacity>
               )}
               
               {!isDownloading && (
                 <TouchableOpacity style={[styles.button, styles.primaryButton]} onPress={handleUpdateNow}>
                   <ThemedText style={styles.primaryButtonText}>
                     {updateInfo.isMandatory ? 'Update Now' : 'Update Now'}
                   </ThemedText>
                 </TouchableOpacity>
               )}
             </View>
           </ThemedView>
         </ThemedView>
       </Modal>
     );
   };
   
   const styles = StyleSheet.create({
     modalContainer: {
       flex: 1,
       justifyContent: 'center',
       alignItems: 'center',
       backgroundColor: 'rgba(0, 0, 0, 0.5)',
     },
     modalContent: {
       width: '80%',
       backgroundColor: 'white',
       borderRadius: 12,
       padding: 20,
       alignItems: 'center',
     },
     title: {
       marginBottom: 16,
       textAlign: 'center',
     },
     message: {
       textAlign: 'center',
       marginBottom: 8,
     },
     version: {
       textAlign: 'center',
       marginBottom: 24,
       fontWeight: 'bold',
     },
     progressContainer: {
       marginVertical: 20,
       alignItems: 'center',
     },
     progressText: {
       marginTop: 8,
     },
     buttonContainer: {
       flexDirection: 'row',
       justifyContent: 'space-around',
       width: '100%',
     },
     button: {
       paddingVertical: 12,
       paddingHorizontal: 24,
       borderRadius: 8,
       minWidth: 100,
     },
     primaryButton: {
       backgroundColor: '#007AFF',
     },
     primaryButtonText: {
       color: 'white',
       textAlign: 'center',
     },
     secondaryButton: {
       backgroundColor: '#E5E5EA',
     },
     secondaryButtonText: {
       color: '#007AFF',
       textAlign: 'center',
     },
   });
   ```

3. Implement update banner for non-critical updates

4. Create progress indicator component

**Expected Outcome**: UI components for update notifications, modals, and progress indicators are implemented.

### 9. Implement Update Checking Strategy

**Objective**: Set up when and how updates are checked.

**Steps**:
1. Create update hook:
   ```typescript
   // src/hooks/useUpdates.ts
   import { useEffect, useCallback } from 'react';
   import { AppState, AppStateStatus } from 'react-native';
   import { useUpdateStore } from '@/stores/updateStore';
   import { UpdateService } from '@/services/updates';
   
   export const useUpdates = () => {
     const {
       updateInfo,
       isChecking,
       lastCheckTimestamp,
       updatePreferences,
       setUpdateInfo,
       setIsChecking,
       setLastCheckTimestamp,
     } = useUpdateStore();
     
     const checkForUpdates = useCallback(async (force = false) => {
       if (!force && isChecking) return;
       
       // Check if enough time has passed since last check
       if (!force && lastCheckTimestamp) {
         const hoursSinceLastCheck = (Date.now() - lastCheckTimestamp) / (1000 * 60 * 60);
         if (hoursSinceLastCheck < updatePreferences.checkInterval) {
           return;
         }
       }
       
       setIsChecking(true);
       
       try {
         const info = await UpdateService.checkForUpdates();
         setUpdateInfo(info);
         setLastCheckTimestamp(Date.now());
       } catch (error) {
         console.error('Error checking for updates:', error);
       } finally {
         setIsChecking(false);
       }
     }, [isChecking, lastCheckTimestamp, updatePreferences.checkInterval, setIsChecking, setUpdateInfo, setLastCheckTimestamp]);
     
     // Check for updates on app launch
     useEffect(() => {
       if (updatePreferences.autoCheck) {
         checkForUpdates();
       }
     }, [checkForUpdates, updatePreferences.autoCheck]);
     
     // Check for updates when app comes to foreground
     useEffect(() => {
       const handleAppStateChange = (nextAppState: AppStateStatus) => {
         if (nextAppState === 'active' && updatePreferences.autoCheck) {
           // Check if app was in background for more than 1 hour
           if (lastCheckTimestamp) {
             const hoursInBackground = (Date.now() - lastCheckTimestamp) / (1000 * 60 * 60);
             if (hoursInBackground > 1) {
               checkForUpdates();
             }
           }
         }
       };
       
       const subscription = AppState.addEventListener('change', handleAppStateChange);
       
       return () => {
         subscription.remove();
       };
     }, [checkForUpdates, lastCheckTimestamp, updatePreferences.autoCheck]);
     
     return {
       updateInfo,
       isChecking,
       checkForUpdates,
     };
   };
   ```

2. Integrate update checking in app initialization:
   ```typescript
   // In app/_layout.tsx
   import { useUpdates } from '@/hooks/useUpdates';
   import { UpdateModal } from '@/components/updates/UpdateModal';
   
   export default function RootLayout() {
     const { updateInfo } = useUpdates();
     const [showUpdateModal, setShowUpdateModal] = React.useState(false);
     
     React.useEffect(() => {
       if (updateInfo?.isAvailable) {
         setShowUpdateModal(true);
       }
     }, [updateInfo]);
     
     return (
       <ThemeProvider value={colorScheme === 'dark' ? DarkTheme : DefaultTheme}>
         <Stack>
           <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
           <Stack.Screen name="modal" options={{ presentation: 'modal', title: 'Modal' }} />
         </Stack>
         <StatusBar style="auto" />
         <UpdateModal 
           visible={showUpdateModal} 
           onClose={() => !updateInfo?.isMandatory && setShowUpdateModal(false)} 
         />
       </ThemeProvider>
     );
   }
   ```

**Expected Outcome**: Update checking is implemented for app launch, resume, and manual triggers.

### 10. Add Update Status to App Settings Screen

**Objective**: Create a settings screen with update information and manual check option.

**Steps**:
1. Create settings screen:
   ```typescript
   // app/(tabs)/settings.tsx
   import React from 'react';
   import { View, StyleSheet, ScrollView, Switch, TouchableOpacity } from 'react-native';
   import { useUpdateStore } from '@/stores/updateStore';
   import { useUpdates } from '@/hooks/useUpdates';
   import { ThemedText } from '@/components/themed-text';
   import { ThemedView } from '@/components/themed-view';
   import Constants from 'expo-constants';
   
   export default function SettingsScreen() {
     const { updatePreferences, setUpdatePreferences } = useUpdateStore();
     const { updateInfo, isChecking, checkForUpdates } = useUpdates();
     
     const handleToggleAutoCheck = (value: boolean) => {
       setUpdatePreferences({ autoCheck: value });
     };
     
     const handleCheckForUpdates = () => {
       checkForUpdates(true);
     };
     
     return (
       <ThemedView style={styles.container}>
         <ScrollView style={styles.scrollView}>
           <ThemedView style={styles.section}>
             <ThemedText type="subtitle">App Information</ThemedText>
             <ThemedText style={styles.infoText}>
               Version: {Constants.manifest?.version || 'Unknown'}
             </ThemedText>
             <ThemedText style={styles.infoText}>
               Runtime: {Constants.manifest?.runtimeVersion || 'Unknown'}
             </ThemedText>
           </ThemedView>
           
           <ThemedView style={styles.section}>
             <ThemedText type="subtitle">Update Settings</ThemedText>
             
             <View style={styles.settingRow}>
               <ThemedText>Auto-check for updates</ThemedText>
               <Switch
                 value={updatePreferences.autoCheck}
                 onValueChange={handleToggleAutoCheck}
               />
             </View>
             
             <TouchableOpacity style={styles.button} onPress={handleCheckForUpdates}>
               <ThemedText style={styles.buttonText}>
                 {isChecking ? 'Checking...' : 'Check for Updates'}
               </ThemedText>
             </TouchableOpacity>
             
             {updateInfo && (
               <ThemedText style={styles.updateStatus}>
                 {updateInfo.isAvailable 
                   ? `Update available: ${updateInfo.version}` 
                   : 'App is up to date'}
               </ThemedText>
             )}
           </ThemedView>
         </ScrollView>
       </ThemedView>
     );
   }
   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
     },
     scrollView: {
       flex: 1,
     },
     section: {
       padding: 16,
       borderBottomWidth: 1,
       borderBottomColor: '#E5E5EA',
     },
     infoText: {
       marginTop: 4,
       fontSize: 16,
     },
     settingRow: {
       flexDirection: 'row',
       justifyContent: 'space-between',
       alignItems: 'center',
       marginTop: 16,
     },
     button: {
       marginTop: 16,
       backgroundColor: '#007AFF',
       paddingVertical: 12,
       paddingHorizontal: 16,
       borderRadius: 8,
       alignItems: 'center',
     },
     buttonText: {
       color: 'white',
       fontWeight: '600',
     },
     updateStatus: {
       marginTop: 16,
       fontStyle: 'italic',
     },
   });
   ```

2. Add settings tab to navigation:
   ```typescript
   // In app/(tabs)/_layout.tsx
   <Tabs.Screen
     name="settings"
     options={{
       title: 'Settings',
       tabBarIcon: ({ color }) => <IconSymbol size={28} name="gear" color={color} />,
     }}
   />
   ```

**Expected Outcome**: Settings screen is created with update information and manual check option.

### 11. Implement Mandatory vs Optional Update Flows

**Objective**: Differentiate between mandatory and optional updates with appropriate UI behavior.

**Steps**:
1. Enhance update modal to handle mandatory updates:
   ```typescript
   // In src/components/updates/UpdateModal.tsx
   // Modify the modal to prevent closing for mandatory updates
   
   // Update the onClose function
   const handleOnClose = () => {
     if (updateInfo?.isMandatory) {
       // Don't allow closing for mandatory updates
       return;
     }
     onClose();
   };
   
   // Update the modal props
   <Modal 
     visible={visible} 
     animationType="slide" 
     transparent
     onRequestClose={handleOnClose}
   >
     // ... rest of modal content
   </Modal>
   ```

2. Implement blocking UI for critical updates:
   ```typescript
   // src/components/updates/MandatoryUpdateScreen.tsx
   import React from 'react';
   import { View, StyleSheet, ActivityIndicator } from 'react-native';
   import { useUpdateStore } from '@/stores/updateStore';
   import { UpdateService } from '@/services/updates';
   import { ThemedText } from '@/components/themed-text';
   import { ThemedView } from '@/components/themed-view';
   
   export const MandatoryUpdateScreen: React.FC = () => {
     const { updateInfo, isDownloading, downloadProgress, setIsDownloading, setDownloadProgress } = useUpdateStore();
     
     React.useEffect(() => {
       const handleUpdate = async () => {
         try {
           setIsDownloading(true);
           setDownloadProgress(0);
           
           // Simulate progress updates
           const progressInterval = setInterval(() => {
             setDownloadProgress((prev) => {
               if (prev >= 90) {
                 clearInterval(progressInterval);
                 return prev;
               }
               return prev + 10;
             });
           }, 200);
           
           await UpdateService.fetchUpdate();
           clearInterval(progressInterval);
           setDownloadProgress(100);
         } catch (error) {
           console.error('Error updating:', error);
           setIsDownloading(false);
         }
       };
       
       if (updateInfo?.isMandatory && !isDownloading) {
         handleUpdate();
       }
     }, [updateInfo, isDownloading, setIsDownloading, setDownloadProgress]);
     
     return (
       <ThemedView style={styles.container}>
         <ThemedText type="title" style={styles.title}>
           Mandatory Update Required
         </ThemedText>
         
         <ThemedText style={styles.message}>
           {updateInfo?.message || 'A critical update is required to continue using the app.'}
         </ThemedText>
         
         <View style={styles.progressContainer}>
           <ActivityIndicator size="large" />
           <ThemedText style={styles.progressText}>
             {isDownloading ? `Downloading... ${downloadProgress}%` : 'Preparing update...'}
           </ThemedText>
         </View>
       </ThemedView>
     );
   };
   
   const styles = StyleSheet.create({
     container: {
       flex: 1,
       justifyContent: 'center',
       alignItems: 'center',
       padding: 20,
     },
     title: {
       marginBottom: 16,
       textAlign: 'center',
     },
     message: {
       textAlign: 'center',
       marginBottom: 32,
     },
     progressContainer: {
       alignItems: 'center',
     },
     progressText: {
       marginTop: 16,
     },
   });
   ```

3. Integrate mandatory update screen in app layout:
   ```typescript
   // In app/_layout.tsx
   import { MandatoryUpdateScreen } from '@/components/updates/MandatoryUpdateScreen';
   
   export default function RootLayout() {
     const { updateInfo } = useUpdates();
     const [showUpdateModal, setShowUpdateModal] = React.useState(false);
     
     React.useEffect(() => {
       if (updateInfo?.isAvailable) {
         if (updateInfo.isMandatory) {
           // For mandatory updates, we'll show the blocking screen
           return;
         }
         setShowUpdateModal(true);
       }
     }, [updateInfo]);
     
     // If mandatory update is available, show the blocking screen
     if (updateInfo?.isMandatory) {
       return <MandatoryUpdateScreen />;
     }
     
     return (
       // ... normal app layout
     );
   }
   ```

**Expected Outcome**: Mandatory updates block app usage until installed, while optional updates can be postponed.

### 12. Add Update Monitoring and Analytics

**Objective**: Track update-related events and user behavior.

**Steps**:
1. Create analytics service:
   ```typescript
   // src/services/analytics.ts
   interface UpdateAnalyticsEvent {
     event: 'update_check' | 'update_available' | 'update_downloaded' | 'update_failed' | 'update_accepted' | 'update_dismissed';
     timestamp: number;
     data?: {
       version?: string;
       isMandatory?: boolean;
       error?: string;
       downloadTime?: number;
     };
   }
   
   class AnalyticsService {
     private static events: UpdateAnalyticsEvent[] = [];
     
     static logEvent(event: UpdateAnalyticsEvent['event'], data?: UpdateAnalyticsEvent['data']) {
       const newEvent: UpdateAnalyticsEvent = {
         event,
         timestamp: Date.now(),
         data,
       };
       
       this.events.push(newEvent);
       console.log('Analytics Event:', newEvent);
       
       // In a real implementation, you would send this to your analytics service
       // this.sendToAnalyticsService(newEvent);
     }
     
     static getEvents(): UpdateAnalyticsEvent[] {
       return [...this.events];
     }
     
     static clearEvents() {
       this.events = [];
     }
     
     // This would be implemented to send to your actual analytics service
     private static async sendToAnalyticsService(event: UpdateAnalyticsEvent) {
       // Implementation depends on your analytics provider
       // e.g., Firebase Analytics, Amplitude, etc.
     }
   }
   
   export default AnalyticsService;
   ```

2. Integrate analytics in update service:
   ```typescript
   // In src/services/updates/index.ts
   import AnalyticsService from '@/services/analytics';
   
   export class UpdateService {
     static async checkForUpdates(): Promise<UpdateInfo> {
       try {
         AnalyticsService.logEvent('update_check');
         
         // ... existing code ...
         
         if (update.isAvailable) {
           AnalyticsService.logEvent('update_available', {
             version: latestVersion,
             isMandatory: forceUpdate || this.isVersionBelowCurrent(minVersion),
           });
         }
         
         // ... rest of the code
       } catch (error) {
         AnalyticsService.logEvent('update_failed', {
           error: error.message,
         });
         // ... error handling
       }
     }
     
     static async fetchUpdate(): Promise<void> {
       const startTime = Date.now();
       
       try {
         const update = await Updates.fetchUpdateAsync();
         const downloadTime = Date.now() - startTime;
         
         if (update.isNew) {
           AnalyticsService.logEvent('update_downloaded', {
             downloadTime,
           });
           await Updates.reloadAsync();
         }
       } catch (error) {
         AnalyticsService.logEvent('update_failed', {
           error: error.message,
         });
         throw error;
       }
     }
   }
   ```

3. Track user interactions with update UI:
   ```typescript
   // In src/components/updates/UpdateModal.tsx
   import AnalyticsService from '@/services/analytics';
   
   const handleUpdateNow = async () => {
     AnalyticsService.logEvent('update_accepted', {
       version: updateInfo.version,
       isMandatory: updateInfo.isMandatory,
     });
     
     // ... existing code
   };
   
   const handleOnClose = () => {
     if (updateInfo?.isMandatory) {
       return;
     }
     
     AnalyticsService.logEvent('update_dismissed', {
       version: updateInfo.version,
       isMandatory: updateInfo.isMandatory,
     });
     
     onClose();
   };
   ```

**Expected Outcome**: Update-related events are tracked for analytics and monitoring purposes.

### 13. Test OTA Updates in Development

**Objective**: Verify the update flow works correctly in a development environment.

**Steps**:
1. Set up development update channel:
   ```bash
   eas channel:create --name development
   ```

2. Configure app.json for development updates:
   ```json
   {
     "expo": {
       "updates": {
         "channel": "development"
       }
     }
   }
   ```

3. Create a test update:
   - Make a small change to the app (e.g., update a text string)
   - Publish the update:
     ```bash
     eas update --branch development --message "Test update"
     ```

4. Test the update flow:
   - Run the app in development mode
   - Verify the update is detected
   - Test the download and reload process
   - Verify the app reloads with the new content

5. Test different scenarios:
   - Mandatory vs optional updates
   - Network interruptions during download
   - Error handling

**Expected Outcome**: The update flow is tested and verified to work correctly in development.

### 14. Document Update Publishing Workflow

**Objective**: Create documentation for the update publishing process.

**Steps**:
1. Create update workflow documentation:
   ```markdown
   # Update Publishing Workflow
   
   ## Development Updates
   
   1. Make changes to the app
   2. Test changes locally
   3. Publish to development channel:
      ```
      eas update --branch development --message "Description of changes"
      ```
   4. Test on development devices
   
   ## Staging Updates
   
   1. Ensure all changes are tested in development
   2. Publish to staging channel:
      ```
      eas update --branch staging --message "Description of changes"
      ```
   3. Test on staging devices
   
   ## Production Updates
   
   1. Ensure all changes are approved and tested
   2. Publish to production channel:
      ```
      eas update --branch production --message "Description of changes"
      ```
   3. Monitor update adoption and error rates
   
   ## Firebase Remote Config Updates
   
   1. Update Firebase Remote Config parameters in the Firebase Console
   2. Publish changes to users
   3. Monitor the effect on update behavior
   
   ## Rollback Procedure
   
   If an update causes issues:
   
   1. Identify the problematic update
   2. Roll back to a previous version:
      ```
      eas update --rollback --branch [branch-name]
      ```
   3. Monitor the rollback process
   4. Investigate and fix the issue
   5. Publish a new update when ready
   ```

2. Add the documentation to the project repository

**Expected Outcome**: Complete documentation for the update publishing workflow is created and added to the project.

## Implementation Timeline

The implementation can be broken down into the following phases:

### Phase 1: Basic Setup (Days 1-2)
- Install and configure expo-updates package
- Set up EAS Update configuration in app.json
- Create EAS project and link to app
- Configure runtime version policy

### Phase 2: Firebase Integration (Days 2-3)
- Install and set up Firebase Remote Config
- Configure Remote Config parameters
- Test Firebase integration

### Phase 3: Core Update Service (Days 3-4)
- Create update service in /src/services/updates
- Create Zustand store for update state management
- Implement version comparison logic

### Phase 4: UI Components (Days 4-5)
- Build update notification UI components
- Implement update checking strategy
- Add update status to app settings screen

### Phase 5: Advanced Features (Days 5-6)
- Implement mandatory vs optional update flows
- Add update monitoring and analytics
- Test OTA updates in development

### Phase 6: Documentation and Finalization (Day 7)
- Document update publishing workflow
- Final testing and bug fixes
- Prepare for production deployment

## Testing Strategy

### Unit Tests
- Update service methods
- Version comparison logic
- State management actions

### Integration Tests
- Firebase Remote Config integration
- Update checking and fetching
- UI component interactions

### End-to-End Tests
- Complete update flow from detection to reload
- Mandatory update blocking behavior
- Error handling and recovery

### Manual Testing
- Update detection on app launch
- Update detection on app resume
- Manual update checking
- Different network conditions
- Various update scenarios (mandatory, optional, silent)

## Risk Mitigation

### Potential Risks
1. Update failures causing app instability
2. Mandatory updates blocking users unnecessarily
3. Network issues affecting update downloads
4. Version compatibility issues

### Mitigation Strategies
1. Implement robust error handling and rollback mechanisms
2. Test mandatory updates thoroughly before deployment
3. Add retry logic for network failures
4. Implement strict version compatibility checks
5. Use staging channel for testing before production

## Success Criteria

The implementation will be considered successful when:

1. Users receive timely notifications about available updates
2. Mandatory updates are properly enforced
3. Optional updates can be postponed by users
4. Update progress is clearly communicated
5. Update failures are handled gracefully
6. Analytics provide insights into update adoption
7. The update workflow is documented and repeatable

## Conclusion

This comprehensive plan outlines the implementation of Expo Updates with Firebase Remote Config for the Molo Client App. Following this plan will result in a robust update system that ensures users always have the latest version of the app while providing flexibility for different update scenarios.