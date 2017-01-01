Welcome to the express-firebase wiki!

## Background
You may currently have a **serverless** Firebase app, seems good for simple application.

But as the app grows, you may need a **server** which offers:
- 3rd party integrations
  - Stripe, Paypal, etc.
  - yes, you must not store their **secrets key** on client side!
- Custom Authentication
- Custom REST API
- Server-side capable operations
  - Logic that must be kept/run on trusted server
  - Hardware intensive operations that cannot be run on client browser/devices

You may take a look at [this Firebase blog: Where does Firebase fit in your app?](https://firebase.googleblog.com/2013/03/where-does-firebase-fit-in-your-app.html)

## Introduction
With this starter, you can start your **own Application Server** to be consumed by your Firebase app, while using Firebase Auth for authorization. 

The client app just need to request to the server with `Authorization: Bearer <firebase-access-token>` header.

On the server, each request to `/api` will be checked by middleware. If the token is good, the response will be injected with decodedToken as `user` variable which you can access with `response.locals.user`, otherwise, it will send 401 response.

The middleware can also be applied to other routes as well, feel free to custom it your way.