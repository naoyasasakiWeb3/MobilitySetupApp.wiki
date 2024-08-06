## Creating and Applying a Layout Component
> 2024-08-05

### Topic of Knowledge:
- **Creating and Applying a Layout Component**
  - Create a `layout.tsx` file to define the overall design of the application:

    ```typescript
    import React from 'react';
    import { View, StyleSheet, Text, SafeAreaView } from 'react-native';

    const Layout: React.FC<{ children: React.ReactNode }> = ({ children }) => {
      return (
        <SafeAreaView style={styles.container}>
          <View style={styles.header}>
            <Text>Header</Text>
            {/* ヘッダーの内容 */}
          </View>
          <View style={styles.main}>
            {children}
          </View>
          <View style={styles.footer}>
            <Text>Footer</Text>
            {/* フッターの内容 */}
          </View>
        </SafeAreaView>
      );
    };

    const styles = StyleSheet.create({
      container: {
        flex: 1,
        backgroundColor: '#f0f0f0', // グレーの背景
      },
      header: {
        flex: 2, // 全体の20%をヘッダーに割り当て
        justifyContent: 'center',
        alignItems: 'center',
        padding: 10,
      },
      main: {
        flex: 8, // 全体の60%をメインに割り当て
        backgroundColor: '#ffffff', // 中央部の白抜き
        padding: 20,
        borderTopLeftRadius: 20, // 左上の角を丸くする
        borderTopRightRadius: 20, // 右上の角を丸くする
        borderBottomLeftRadius: 20, // 左下の角を丸くする
        borderBottomRightRadius: 20, // 右下の角を丸くする
      },
      footer: {
        flex: 1, // 全体の10%をフッターに割り当て
        justifyContent: 'center',
        alignItems: 'center',
        padding: 10,
      },
    });

    export default Layout;
    ```

  - Modify `App.tsx` to include the new layout component:

    ```typescript
    import React from 'react';
    import { NavigationContainer } from '@react-navigation/native';
    import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
    import { createNativeStackNavigator } from '@react-navigation/native-stack';
    import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
    import { StatusBar } from 'expo-status-bar';
    import RootProvider from './providers';
    import { Web3Modal } from "@web3modal/wagmi-react-native";
    import Home from './components/Home';
    import Account from './components/Account';
    import Layout from './components/Layout';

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
                  <Tab.Screen name="Home" component={HomeScreen} />
                  <Tab.Screen name="Account" component={AccountScreen} />
                </Tab.Navigator>
              </NavigationContainer>
            </Layout>
            <StatusBar style="auto" />
          </RootProvider>
        </QueryClientProvider>
      );
    }
    ```

### Key Points:
- **Creating and Applying a Layout Component**
  - Create a `layout.tsx` file to define the application's layout.
  - Modify `App.tsx` to use the `Layout` component to wrap the application's main content.
  - Include `QueryClientProvider`, `RootProvider`, and `Web3Modal` in the layout.
  - Set up bottom tab navigation with `Home` and `Account` screens.