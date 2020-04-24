# Folder Structure
### _Best Practices_

`assets` — I use up to 3 folders in here: fonts, icons, and images

`components` — This is where you’ll place all your shared React components. Usually, these components are the ones that we call “dummy”, that have no state logic and can be easily reused across the app.

`views` — These are our application screens, the ones that we navigate from one to another. These are also React components, but they are the ones that we call containers because they contain their own state.

`modules` — There are pieces that have no corresponding view part (JSX). Typical examples of that are the colors module (contains all the app colors) and the utils module (contains utility functions that are being reused).

`services` — These are the functions that wrap the API calls.

`i18n` — These are the translation strings for users of different language and locale


from [medium.com](https://medium.com/react-native-training/best-practices-for-creating-react-native-apps-part-1-66311c746df3)