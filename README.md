# KUNIM — Smart Daily Planner & Study Timer (Expo / React Native)

Run:
    npm install
    npx expo install --fix      # aligns package versions with your Expo SDK
    npx expo start              # press a (Android) or i (iOS), or scan the QR in Expo Go

Notes
- Timer state is stored as timestamps (endAt) and recovered on resume; OS notifications are scheduled for
  the end of focus and break so alerts arrive while the app is minimized or the phone is locked.
- Notifications that fire while the app is killed work in a development/production build (Expo Go on
  Android has limited notification support in recent SDKs).
- Data: AsyncStorage key "kunim_v1" (profile, tasks, language, theme, duration, sessions, daily stats).
