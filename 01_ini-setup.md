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

### Key Points:
- **Creating a Base Template**
  - `npx create-expo-app --template`

- **Setting Up WalletConnect**
  - Create a WalletConnect project and obtain a project ID.

- **Installing Necessary Packages**
  - Install Web3Modal, Wagmi, Viem, Tanstack React Query.
  - Install React Native Async Storage, React Native Get Random Values, React Native SVG, React Native Modal, React Native Community NetInfo, WalletConnect React Native Compat, Expo Application.