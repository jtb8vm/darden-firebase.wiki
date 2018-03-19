Welcome to the wiki for setting up Google Firebase. Google Firebase is an example of Infrastructure As a Service, where Google manages all of your cloud infrastructure for web-mobile apps so that you don't have to. Other examples include Amazon AWS and Microsoft Azure, where these companies host all of your servers and databases externally at a price. The great thing about using these services is that most of the time, there are tools you can use to get up and running quickly. One major downside is the associated cost. Thankfully, for our purposes we can stick to Google's free tools in order to easily demonstrate how one would handle creating, managing, and authenticating users. In this tutorial, we will simply be setting up our Google Firebase application using Google's Firebase Console. Follows Google Firebase documentation for [user management and authentication](https://firebase.google.com/docs/auth).

**Prerequisites**:
- You need a valid Google login to use Firebase.

### Overview

**Server Side** in Google Firebase (no code required!)
- Create a server-side application (this is your "backend" used to keep track of and authenticate users).
- Add Google Firebase's pre-built user authentication to this backend application.

**Client side** in JSFiddle (or wherever, really)
- Authenticate the user with email / password.

---
### Server side (Google Firebase)
---
- To get started visit [Google Firebase Console](https://console.firebase.google.com/).

![](https://user-images.githubusercontent.com/9642167/37612700-4e68855a-2b7c-11e8-987e-6f55210614dc.png)
- Once you are logged in with a valid Google account, Create a new project and give it a title. Click "Create Project".

![](https://user-images.githubusercontent.com/9642167/37612939-0c6c29bc-2b7d-11e8-86a8-0b54820f36c8.png)
- Go ahead and select "Authentication" on the left sidebar underneath "Develop" (pictured below). Once you're here, select "Set up Sign-In Method".

![](https://user-images.githubusercontent.com/9642167/37613082-754bb5ec-2b7d-11e8-962d-ac4213a93305.png)
- Now we want to Enable Email / Password login to our Google Firebase account. Once we enable this, we allow authentication against our registry of verified users.

![](https://user-images.githubusercontent.com/9642167/37613516-95855092-2b7e-11e8-94dd-6225edb92201.png)
- At this point, we can add users to our application's built-in, Google-maintained database. Go ahead and add a user for yourself, using the your email and a unique password.

![](https://user-images.githubusercontent.com/9642167/37614016-ea7cf324-2b7f-11e8-8258-8a4d8a7cd151.png)
- We now have everything we need to test out authentication. Just to recap, we created an application in Google's Firebase Cloud Infrastructure and added user authentication by email/password. Then, we created a user for ourselves to test that this authentication actually works. Next, we will need to connect to this application from our client-side code in JSFiddle.
---
### Client side code
---
Grabbing some code snippets here for future use:

We will need two script references for the firebase-app and firebase-auth tools. Used to configure the Firebase JS SDK.
"You can reduce the amount of code your app uses by just including the features you need. The individually installable components are:

- firebase-app - The core firebase client (required).
- firebase-auth - Firebase Authentication (optional).
"

```
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase-auth.js"></script>
<script>
  // Initialize Firebase
  // TODO: Replace with your project's API_KEY and PROJECT_ID
  var config = {
    apiKey: "<API_KEY>",
    authDomain: "<PROJECT_ID>.firebaseapp.com",
  };
  firebase.initializeApp(config);
</script>
```
