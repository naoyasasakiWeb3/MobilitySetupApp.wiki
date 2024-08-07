## Setting Gradient Background
> 2024-08-05

### Topic of Knowledge:
- **Setting Gradient Background**
  - Install the `expo-linear-gradient` package:
    ```bash
    npm install --save expo-linear-gradient
    ```
  - Modify the `layout.tsx` file to include gradient colors:

    ```typescript
    import React from 'react';
    import { View, StyleSheet, Text, SafeAreaView } from 'react-native';
    import { LinearGradient } from 'expo-linear-gradient';
    import Header from './Header';

    const Layout: React.FC<{ children: React.ReactNode }> = ({ children }) => {
      return (
        <LinearGradient
          colors={['#041048', '#9b83bf', '#0a0a25']} // グラデーションの色
          style={styles.container}
        >
          <SafeAreaView style={styles.safeArea}>
            <View style={styles.header}>
              <Header />
            </View>
            <View style={styles.main}>
              {children}
            </View>
            <View style={styles.footer}>
              <Text>Footer</Text>
              {/* フッターの内容 */}
            </View>
          </SafeAreaView>
        </LinearGradient>
      );
    };

    const styles = StyleSheet.create({
      container: {
        flex: 1,
      },
      safeArea: {
        flex: 1,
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

### Key Points:
- **Setting Gradient Background**
  - Install `expo-linear-gradient` to use gradient backgrounds.
  - Use the `LinearGradient` component to define gradient colors in the layout.
  - Ensure the layout and SafeAreaView styles are properly set for gradient display.