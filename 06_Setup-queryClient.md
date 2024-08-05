## Setting Up QueryClient
> 2024-08-05

### Topic of Knowledge:
- **Setting Up QueryClient**
  - Add the following code to `App.tsx` to set up QueryClient:

    ```typescript
    import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
    import { StatusBar } from 'expo-status-bar';
    import { Text, View } from 'react-native';
    import { styled } from 'nativewind';
    import RootProvider from './providers';
    import { Web3Modal } from "@web3modal/wagmi-react-native"

    // 0. Setup queryClient
    const queryClient = new QueryClient();

    const StyledView = styled(View);
    const StyledText = styled(Text);

    export default function App() {
      return (
        <RootProvider>
          <QueryClientProvider client={queryClient}>
            <Web3Modal />
            <StyledView className="flex-1 bg-white items-center justify-center">
              <StyledText className="text-lg text-blue-500">Open up App.tsx to start working on your app!</StyledText>
              <StatusBar style="auto" />
            </StyledView>
          </QueryClientProvider>
        </RootProvider>
      );
    }
    ```

### Key Points:
- **Setting Up QueryClient**
  - Import `QueryClient` and `QueryClientProvider` from `@tanstack/react-query`.
  - Initialize `QueryClient`.
  - Wrap the application in `QueryClientProvider` and pass the `queryClient` instance to it.