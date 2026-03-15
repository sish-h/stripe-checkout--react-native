# Stripe Checkout for React Native
A React Native component that mimics Stripe's iOS component, bringing a seamless payment experience to your mobile app.

## What it does
This component allows you to easily integrate Stripe's payment gateway into your React Native app, providing a native-like experience for your users. It handles the payment flow, including card input, validation, and submission.

## Installation
To get started, run the following command in your terminal:
```bash
npm install stripe-checkout-react-native
```
or
```bash
yarn add stripe-checkout-react-native
```
## Example Usage
Here's a quick example of how to use the component:
```javascript
import React from 'react';
import { View } from 'react-native';
import StripeCheckout from 'stripe-checkout-react-native';

const App = () => {
  const handlePayment = (token) => {
    // Handle payment token
  };

  return (
    <View>
      <StripeCheckout
        amount={1000}
        currency="usd"
        onToken={handlePayment}
      />
    </View>
  );
};
```
## Running the Example
To run the example, clone this repo and navigate to the `example` directory. Run `npm install` or `yarn install` to install the dependencies, then `npm run ios` or `npm run android` to start the app on your simulator or device.