## Using Vector Icons in an Expo App
> 2024-08-05

### Topic of Knowledge:
- **Using Vector Icons**
  - Vector icons are scalable and customizable icons that enhance the user interface without compromising quality. They are included in the Expo SDK, making them easy to integrate into your project.

### Setup Instructions:
1. **Install Expo Vector Icons**:
   - `@expo/vector-icons` comes pre-installed with Expo projects created using `npx create-expo-app`. If needed, you can install it using:
     ```bash
     expo install @expo/vector-icons
     ```

2. **Import and Use Icons**:
   - To use an icon, import the desired icon set and use it in your component. For example, to use Ionicons:
     ```typescript
     import React from 'react';
     import { View, Text } from 'react-native';
     import { Ionicons } from '@expo/vector-icons';

     const IconExample: React.FC = () => (
       <View>
         <Ionicons name="ios-pizza" size={32} color="red" />
         <Text>Enjoy your pizza icon!</Text>
       </View>
     );

     export default IconExample;
     ```

3. **Browsing Icons**:
   - You can browse available icons at [Expo Icons](https://icons.expo.fyi/).

### Key Points:
- **Installation**:
  - Expo vector icons are included by default in Expo projects. Additional installation is generally not required.
  
- **Usage**:
  - Import the icon component from `@expo/vector-icons` and use it in your JSX.
  - Customize icon size and color as needed.

- **Resources**:
  - Browse available icons at the [Expo Icons Directory](https://icons.expo.fyi/).

### Example in `App.tsx`:
Here is how you can integrate the icons into your existing `App.tsx` file:

```typescript
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { StatusBar } from 'expo-status-bar';
import { View, Text } from 'react-native';
import RootProvider from './providers';
import { Web3Modal } from "@web3modal/wagmi-react-native";
import Home from './components/Home';
import Account from './components/Account';
import Layout from './components/Layout';
import { Ionicons } from '@expo/vector-icons';

const queryClient = new QueryClient();
const Tab = createBottomTabNavigator();
const Stack = createNativeStackNavigator();

function HomeScreen() {
  return <Home />;
}

function AccountScreen() {
  return <Account />;
}

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RootProvider>
        <Web3Modal />
        <Layout>
          <NavigationContainer>
            <Tab.Navigator>
              <Tab.Screen name="Home" component={HomeScreen} options={{
                tabBarIcon: ({ color, size }) => (
                  <Ionicons name="home" color={color} size={size} />
                ),
              }} />
              <Tab.Screen name="Account" component={AccountScreen} options={{
                tabBarIcon: ({ color, size }) => (
                  <Ionicons name="person" color={color} size={size} />
                ),
              }} />
            </Tab.Navigator>
          </NavigationContainer>
        </Layout>
        <StatusBar style="auto" />
      </RootProvider>
    </QueryClientProvider>
  );
}