## Installing NativeWind and TailwindCSS
> 2024-08-05

### Topic of Knowledge:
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

### Key Points:
- **Installing NativeWind and TailwindCSS**
  - Install NativeWind and TailwindCSS.
  - Run `npx tailwindcss init` to create the TailwindCSS configuration file.
  - Update `tailwind.config.js` to include paths to component files.
  - Modify `babel.config.js` to include the NativeWind plugin.