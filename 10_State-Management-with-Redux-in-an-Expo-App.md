## State Management with Redux in an Expo App
> 2024-08-05

### Topic of Knowledge:
- **State Management with Redux**
  - Redux is a predictable state container for JavaScript apps. In this step, we'll set up Redux with Expo using Redux Toolkit and React Redux.

### Setup Instructions:

1. **Install Redux Toolkit and React Redux**:
   - Run the following commands to install the necessary packages:
     ```bash
     expo install @reduxjs/toolkit react-redux
     npm install react-redux
     ```

2. **Create the Redux Store**:
   - Create a `store.ts` file and configure the Redux store:
     ```typescript
     import { configureStore } from '@reduxjs/toolkit';
     import nftReducer from './nftSlice';

     const store = configureStore({
       reducer: {
         nft: nftReducer,
       },
     });

     export default store;
     ```

3. **Create a Slice**:
   - Create a `nftSlice.ts` file to manage the NFT-related state:
     ```typescript
     import { createSlice } from '@reduxjs/toolkit';

     const nftSlice = createSlice({
       name: 'nft',
       initialState: {
         nftData: null,
         loading: false,
         error: null,
       },
       reducers: {
         fetchNFTRequest: (state) => {
           state.loading = true;
           state.error = null;
         },
         fetchNFTSuccess: (state, action) => {
           state.loading = false;
           state.nftData = action.payload;
         },
         fetchNFTFailure: (state, action) => {
           state.loading = false;
           state.error = action.payload;
         },
       },
     });

     export const { fetchNFTRequest, fetchNFTSuccess, fetchNFTFailure } = nftSlice.actions;
     export default nftSlice.reducer;
     ```

4. **Wrap the Root Component with the Provider**:
   - Modify your root component (`App.tsx`) to include the Redux `Provider`:
     ```typescript
     import React from 'react';
     import { Provider } from 'react-redux';
     import store from './redux/store';
     import App from './App';

     export default function RootApp() {
       return (
         <Provider store={store}>
           <App />
         </Provider>
       );
     }
     ```

5. **Using Redux in a Component**:
   - Use the Redux state and dispatch actions in a component (`Account.tsx`):
     ```typescript
     import React, { useEffect, useState, useCallback } from 'react';
     import { View, Text, StyleSheet, Button } from 'react-native';
     import { useAccount } from 'wagmi';
     import { useDispatch, useSelector } from 'react-redux';
     import { useOwnedNftIds, useDamperNftData } from '../../hooks/fetchNftDamper';
     import { fetchNFTRequest, fetchNFTSuccess, fetchNFTFailure } from '../../redux/nftSlice';

     const Account: React.FC = () => {
       const { address } = useAccount();
       const dispatch = useDispatch();
       const { idData: ownedNftIds, isPending, isError, refetch: refetchOwnedNftIds } = useOwnedNftIds(address as `0x${string}`);
       const { nftDataList, isError: fetchNftIsError, refetch: refetchNftData } = useDamperNftData(ownedNftIds);
       const [nftDetails, setNftDetails] = useState<any[]>([]);

       const fetchNftData = useCallback(async () => {
         if (nftDataList.length >= 1) {
           dispatch(fetchNFTRequest());
           try {
             if (fetchNftIsError) {
               throw new Error("Error fetching NFT data");
             }
             if (nftDataList.length === 0) {
               throw new Error("No NFT data found");
             }
             setNftDetails(nftDataList);
             dispatch(fetchNFTSuccess(nftDataList));
           } catch (error: any) {
             dispatch(fetchNFTFailure((error as Error).message));
           }
         }
       }, [nftDataList, fetchNftIsError, dispatch]);

       useEffect(() => {
         fetchNftData();
       }, [nftDataList, dispatch, fetchNftData]);

       const handleRefresh = () => {
         refetchOwnedNftIds();
         refetchNftData();
       };

       return (
         <View style={styles.container}>
           <Button title="更新" onPress={handleRefresh} />
           {nftDetails && nftDetails.map((nft, index) => (
             <Text key={index}>{JSON.stringify(nft)}</Text>
           ))}
           <Text>Account Screen</Text>
         </View>
       );
     };

     const styles = StyleSheet.create({
       container: {
         flex: 1,
         backgroundColor: '#FFFFFF',
         justifyContent: 'center',
         alignItems: 'center',
       },
     });

     export default Account;
     ```

### Key Points:
- **Redux Setup**:
  - Install `@reduxjs/toolkit` and `react-redux`.
  - Create a Redux store and slices for managing state.
  - Use Redux in your components by dispatching actions and accessing the state via `useSelector`.

- **Integration**:
  - Wrap the root component with the `Provider` to pass the store to your React components.
  - Handle asynchronous operations and errors effectively with Redux actions and reducers.

### References:
- [Redux Toolkit Documentation](https://redux-toolkit.js.org/)
- [React Redux Documentation](https://react-redux.js.org/)