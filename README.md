# DevLink account access

A React interface for creating an account and signing in to a freelance marketplace. Firebase Authentication handles email credentials and Google sign-in.

## How it works

[App.js](src/App.js) routes visitors between the home page, registration and login. [SignIn.jsx](src/components/NavLinks/SignIn.jsx) handles form submission and the Google popup. [SignUp.jsx](src/components/NavLinks/SignUp.jsx) handles registration.

## Local setup

Install dependencies with `npm install`, configure a development Firebase project with the relevant sign-in providers, then run `npm start`. Test a new account, an incorrect password and a cancelled Google sign-in. The newsletter service has separate dependencies in [server](server/).
