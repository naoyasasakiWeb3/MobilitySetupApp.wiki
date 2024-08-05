## React Native Application Development
> 2024-08-05

### Topic of Knowledge:
- **Creating a Base Template**
  - Execute `npx create-expo-app --template` to create the base template files.

- **Setting Up WalletConnect**
  - Create a project on WalletConnect and obtain a project ID.
  - If you don't have a WalletConnect account, create a new one.

- **Installing Necessary Packages**
  - Execute the following command to install Web3Modal, Wagmi, Viem, and Tanstack React Query:
    ```bash
    npx expo install @web3modal/wagmi-react-native wagmi viem @tanstack/react-query
    ```
  - Execute the following command to install additional required packages:
    ```bash
    npx expo install @react-native-async-storage/async-storage react-native-get-random-values react-native-svg react-native-modal @react-native-community/netinfo @walletconnect/react-native-compat expo-application
    ```

- **Installing NativeWind and TailwindCSS**
  - Execute the following command to install NativeWind:
    ```bash
    npm install nativewind
    ```
  - Execute the following command to install TailwindCSS:
    ```bash
    npm install --save-dev tailwindcss@3.3.2
    ```
  - Run the following command to create a `tailwind.config.js` file:
    ```bash
    npx tailwindcss init
    ```
  - Update the `tailwind.config.js` file to include the paths to all component files:
    ```js
    // tailwind.config.js

    module.exports = {
      content: ["./App.{js,jsx,ts,tsx}", "./<custom directory>/**/*.{js,jsx,ts,tsx}"],
      theme: {
        extend: {},
      },
      plugins: [],
    }
    ```
  - Modify the `babel.config.js` file to include the NativeWind plugin:
    ```js
    // babel.config.js
    module.exports = function (api) {
      api.cache(true);
      return {
        presets: ["babel-preset-expo"],
        plugins: ["nativewind/babel"],
      };
    };
    ```

- **Modifying Web3Modal**
  - Create an `.env` file and add the following example code:
    ```env
    # Expo Metadata
    EXPO_PUBLIC_METADATA_NAME="AppKit RN"
    EXPO_PUBLIC_METADATA_DESCRIPTION="AppKit RN Example"
    EXPO_PUBLIC_METADATA_URL="https://walletconnect.com"
    EXPO_PUBLIC_METADATA_ICONS="https://avatars.githubusercontent.com/u/37784886"
    EXPO_PUBLIC_METADATA_REDIRECT_NATIVE="YOUR_APP_SCHEME://"
    EXPO_PUBLIC_METADATA_REDIRECT_UNIVERSAL="YOUR_APP_UNIVERSAL_LINK.com"

    # WalletConnect - See https://cloud.walletconnect.com
    EXPO_PUBLIC_WALLET_CONNECT_PROJECT_ID="YOUR_PROJECT_ID"

    # Chain
    EXPO_PUBLIC_CHAIN_ID=97
    EXPO_PUBLIC_CHAIN_NAME="bscTestnet"
    EXPO_PUBLIC_CHAIN_NETWORK="Binance Smart Chain"
    EXPO_PUBLIC_CHAIN_NATIVECURRENCY_DECIMALS=18
    EXPO_PUBLIC_CHAIN_NATIVECURRENCY_NAME="Binance Coin"
    EXPO_PUBLIC_CHAIN_NATIVECURRENCY_SYMBOL="BNB"
    EXPO_PUBLIC_CHAIN_RPC_URL="https://data-seed-prebsc-1-s1.binance.org:8545/"
    EXPO_PUBLIC_CHAIN_BLOCKEXPLORER_NAME="BscScan"
    EXPO_PUBLIC_CHAIN_BLOCKEXPLORER_URL="https://testnet.bscscan.com"
    ```
  - Create a folder `example/providers` and files `index.tsx`, `wagmi.tsx`.

  - Add the following code to `wagmi.tsx`:
    ```typescript
    // Imports
    // ========================================================
    import "@walletconnect/react-native-compat";
    import {
      createWeb3Modal,
      defaultWagmiConfig,
    } from "@web3modal/wagmi-react-native";
    import { defineChain } from "viem";
    import { WagmiConfig } from "wagmi";

    // Config
    // ========================================================
    // 1. Get projectId at https://cloud.walletconnect.com
    const projectId = `${process.env.EXPO_PUBLIC_WALLET_CONNECT_PROJECT_ID}`;

    if (!projectId) throw Error('Error: Missing `EXPO_PUBLIC_WALLET_CONNECT_PROJECT_ID`.');

    // 2. Create config for our app - defined by our env vars
    const metadata = {
      name: `${process.env.EXPO_PUBLIC_METADATA_NAME}`,
      description: `${process.env.EXPO_PUBLIC_METADATA_DESCRIPTION}`,
      url: `${process.env.EXPO_PUBLIC_METADATA_URL}`,
      icons: [`${process.env.EXPO_PUBLIC_METADATA_ICONS}`],
      redirect: {
        native: `${process.env.EXPO_PUBLIC_METADATA_REDIRECT_NATIVE}`,
        universal: `${process.env.EXPO_PUBLIC_METADATA_REDIRECT_UNIVERSAL}`,
      },
    };

    // 3. Configure our custom chain - Note this is needed for wagmi and viem v1
    /**
     * @dev Custom chain configuration
     */
    const chainConfiguration = defineChain({
      id: parseInt(`${process.env.EXPO_PUBLIC_CHAIN_ID}`),
      name:`${process.env.EXPO_PUBLIC_CHAIN_NAME}`,
      network: `${process.env.EXPO_PUBLIC_CHAIN_NETWORK}`,
      nativeCurrency: {
        decimals: parseInt(`${process.env.EXPO_PUBLIC_CHAIN_NATIVECURRENCY_DECIMALS}`),
        name: `${process.env.EXPO_PUBLIC_CHAIN_NATIVECURRENCY_NAME}`,
        symbol:`${process.env.EXPO_PUBLIC_CHAIN_NATIVECURRENCY_SYMBOL}`,
      },
      rpcUrls: {
        default: {
          http: [`${process.env.EXPO_PUBLIC_CHAIN_RPC_URL}`],
        },
        public: {
          http: [`${process.env.EXPO_PUBLIC_CHAIN_RPC_URL}`],
        },
      },
      blockExplorers: {
        default: { 
          name: `${process.env.EXPO_PUBLIC_CHAIN_BLOCKEXPLORER_NAME}`,
          url: `${process.env.EXPO_PUBLIC_CHAIN_BLOCKEXPLORER_URL}` 
        },
      },
    });

    /**
     * @dev supported chains
     */
    const chains = [chainConfiguration];

    /**
     * 
     */
    const wagmiConfig = defaultWagmiConfig({ chains, projectId, metadata });

    // 4. Create modal configuration
    createWeb3Modal({
      projectId,
      chains,
      wagmiConfig,
    });

    // Provider
    // ========================================================
    export default function Wagmi({ children }: { children: React.ReactNode }) {
      return <WagmiConfig config={wagmiConfig}>{children}</WagmiConfig>
    };
    ```

  - Add the following code to `index.tsx`:
    ```typescript
    // Imports
    // ========================================================
    import WagmiProvider from "./wagmi";

    // Root Provider
    // ========================================================
    export default function RootProvider({ children }: { children: React.ReactNode }) {
      return <WagmiProvider>{children}</WagmiProvider>
    };
    ```

  - Modify `App.tsx` as follows:
    ```typescript
    import { StatusBar } from 'expo-status-bar';
    import { Text, View } from 'react-native';
    import { styled } from 'nativewind';
    import RootProvider from './providers';
    import { Web3Modal } from "@web3modal/wagmi-react-native"

    const StyledView = styled(View);
    const StyledText = styled(Text);

    export default function App() {
      return (
        <RootProvider>
          <Web3Modal />
          <StyledView className="flex-1 bg-white items-center justify-center">
            <StyledText className="text-lg text-blue-500">Open up App.tsx to start working on your app!</StyledText>
          <StatusBar style="auto" />
        </StyledView>
        </RootProvider>
      );
    }
    ```

### Key Points:
- **Creating a Base Template**
  - `npx create-expo-app --template`

- **Setting Up WalletConnect**
  - Create a WalletConnect project and obtain a project ID.

- **Installing Necessary Packages**
  - Install Web3Modal, Wagmi, Viem, Tanstack React Query.
  - Install React Native Async Storage, React Native Get Random Values, React Native SVG, React Native Modal, React Native Community NetInfo, WalletConnect React Native Compat, Expo Application.

- **Installing NativeWind and TailwindCSS**
  - Install NativeWind and TailwindCSS.
  - Run `npx tailwindcss init` to create the TailwindCSS configuration file.
  - Update `tailwind.config.js` to include paths to component files.
  - Modify `babel.config.js` to include the NativeWind plugin.

- **Modifying Web3Modal**
  - Create and configure an `.env` file with Expo and WalletConnect settings.
  - Create a `wagmi.tsx` file to configure and provide Wagmi.
  - Create an `index.tsx` file to provide the Wagmi configuration.
  - Modify `App.tsx` to include Web3Modal and integrate the Wagmi provider.