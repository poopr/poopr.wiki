1) Install [node package manager](https://www.npmjs.com/get-npm)

2) Install react:
```
npm install react
```

3) Install react-native:
```
npm install react-native
```

4) Install react-native-maps:
```
npm install react-native-maps --save
react-native link react-native-maps
```

5) Install splash-screen stuff
```
npm i react-native-splash-screen --save
react-native link react-native-splash-screen
```

6) Add headers in Build settings
To fix 'SplashScreen.h' file not found, you have to select your project → Build Settings → Search Paths → Header Search Paths to add:

`../node_modules/react-native-splash-screen/ios`

7) Open Xcode, run the simulator.