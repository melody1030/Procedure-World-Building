# Firebase: accounts and saved configurations

[← Back to the main README](../README.md)

The live site uses Firebase for sign-in and per-user saved settings
([walkthrough](tutorial/firebase-tutorial.md)):

- **Authentication:** "Sign in with Google" in the top bar.
- **Firestore:** **Configurations** saves the current page's settings to your account
  (`users/{uid}/configs`) and loads them back on any device; security rules
  ([`site/firestore.rules`](../site/firestore.rules)) let each user reach only their own data.
- **Hosting:** deployed to [procedural-worlds-d79be.web.app](https://procedural-worlds-d79be.web.app).
- **Storage:** not used (the free Spark plan can't create a bucket), so each save's thumbnail is a
  small JPEG in its Firestore document.

Code: [`site/src/firebase/`](../site/src/firebase) and [`site/src/components/AccountMenu.tsx`](../site/src/components/AccountMenu.tsx).

