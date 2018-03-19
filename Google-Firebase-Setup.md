Welcome to the wiki for setting up Google Firebase. Google Firebase is an example of Infrastructure As a Service, where Google manages all of your cloud infrastructure for web-mobile apps so that you don't have to. Other examples include Amazon AWS and Microsoft Azure, where these companies host all of your servers and databases externally at a price. The great thing about using these services is that most of the time, there are tools you can use to get up and running quickly. One major downside is the associated cost. Thankfully, for our purposes we can stick to Google's free tools in order to demonstrate how one would handle creating, managing, and authenticating users. In this tutorial, we will simply be setting up our Google Firebase application using Google's Firebase Console. 

The steps for setting up Google Firebase for [user management and authentication](https://firebase.google.com/docs/auth) are as follows:

**Server Side** in Google Firebase (no code required!)
- Create server-side application (this is your "backend" used to keep track of and authenticate users)
- Add Google Firebase's pre-built user authentication to this backen application

**Client side**
- Attempt to authenticate user within JSFiddle (TODO: add link)

---
### Server side (Google Firebase)
---
- To get started visit [Google Firebase Console](https://console.firebase.google.com/).
- Once you are logged in with a valid Google account, Create a new project and give it a title.

---
### Client side code
---
Grabbing some code snippets here for future use:

```
<script src="https://www.gstatic.com/firebasejs/4.10.1/firebase.js"></script>
<script>
  // Initialize Firebase
  // TODO: Replace with your project's customized code snippet
  var config = {
    apiKey: "<API_KEY>",
    authDomain: "<PROJECT_ID>.firebaseapp.com",
    databaseURL: "https://<DATABASE_NAME>.firebaseio.com",
    storageBucket: "<BUCKET>.appspot.com",
    messagingSenderId: "<SENDER_ID>",
  };
  firebase.initializeApp(config);
</script>
```

