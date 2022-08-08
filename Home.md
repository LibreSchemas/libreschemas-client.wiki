# LibreSchemas Client Wiki
The LibreSchemas project is a collection of Free and Open Source Software (FOSS), under various Copyleft licenses, that are designed to help those who identify as Neurodivergent. Libre means being “free, having liberty, at liberty” in Spanish and French. The mission of the LibreSchemas project is to create and make FOSS that the Neurodiverse community finds helpful as well as making it accessible for the community to new learn skills and contribute for the benefit of all Neurodiverse people. More information about LibreSchemas can be found at [LibreSchemas.org](https://libreschemas.org/).

## Getting started with LibreSchemas Client using React Native Expo
1. You need to download and install a copy of [Node.JS](https://nodejs.org/) on MacOS or Windows.  We would recommend you install the LTS (Long Term Support) version. 
2. We recommend you download and install [GitHub Desktop](https://desktop.github.com/) to checkout this repository. Read the [GitHub Desktop Documentation](https://docs.github.com/en/desktop).  You could also download a Zip of this repository.
3. You need to open a Command Window in Windows or Terminal for Mac. For Windows: Press Windows+R to open “Run” box. Type “cmd” and then click “OK” to open a regular Command Prompt. Mac: Open Finder, Go to Application, Utilities and Click on Terminals.
5. You will need to become familiar with using the [Command line](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Understanding_client-side_tools/Command_line) interface.  You need to go to the directory where **libreschemas-client** is installed (Git checkout) or unzipped. This involves typing `cd YourDirName` etc..
6. The first command you need to run in the **libreschemas-client** directory is:
`npm install --legacy-peer-deps`
This installs all the packages listed in the `package.json` file into `node_modules` (We are using Node.JS).  All these packages come from [NPM](https://www.npmjs.com).
7. On your Android device or IOS (iPhone or iPad) you need to download the Expo Client from Google Play or the Apple App Store.
  Download: [Expo Client on Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent) or [Expo Client on App Store](https://apps.apple.com/us/app/expo-go/id982107779).
8. Back to your computer, you need to run in the **libreschemas-client** directory:
`expo start`
Assuming this works you should have the client version running on your computer ready to be picked up by an Expo Client.
9. Open the Expo client on your device (using the same WiFi). Expo should show Libreschemas from your computer running.  Just click to launch and the App should run.
10. LibreSchemas Client by default connects to our [LibreSchemas Server](https://github.com/LibreSchemas/libreschemas-server-api-react) hosted on [api.libreschemas.org](https://api.libreschemas.org).  You'll want to run your own [LibreSchemas Server](https://github.com/LibreSchemas/libreschemas-server-api-react) on your computer and edit the .env file to set API_URL to your <localhost:port>.

## Encountering errors or functionality not working as expected
You will sometimes have to debug your app to find out why is it not working.  The [React Native Documentation](https://reactnative.dev/), [Expo Documentation](https://docs.expo.dev/), [React Native Paper](https://callstack.github.io/react-native-paper/) and [React Navigation](https://reactnavigation.org/docs/getting-started/) are helpful in learning and fixing most issues. You will have to be careful not to confuse bugs with [LibreSchemas Server](https://github.com/LibreSchemas/libreschemas-server-api-react) as [LibreSchemas Server](https://github.com/LibreSchemas/libreschemas-server-api-react) serves the Schemas to LibreSchemas Client.

Googling error messages can also show posts from helpful sites like [Stackoverflow](https://stackoverflow.com/) where others encounter similar problems to you. It can sometimes be trial and error but this is how you grow confidence and build experience. Taking regular breaks can be beneficial as well.

## Volunteers needed
LibreSchemas is maintained by volunteers and requires more volunteers to maintain this repository.  If you are interested in learning the skills above or are already proficient then please read [Contributing](https://www.libreschemas.org/contributing) and [Contact Us](https://www.libreschemas.org/contact-us) to get involved.
