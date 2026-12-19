# AI usage log

Using AI never costs marks; a vague or missing log does.
Add a new section every week, before you tag. Did not use AI? Write "None" under Tool(s).

## Week 1
- Tool(s): ChatGPT
- What I asked for: Help making timeline to develop CampusEats based on the Course Overview.
- What I kept, changed or rejected, and why:
    kept: the basic structure of Header.jsx, Footer.jsx. Reason as the first base of our website.
    changed: Having folder /src/components.
    rejected: "< li>Vendors< /li>" , because its not follow the suppose looks of the header.
- One thing the AI got wrong and how I fixed it: remove "< li>Vendors< /li>" 

## Week 2
- Tool(s): None
- What I asked for: None
- What I kept, changed or rejected, and why: None
- One thing the AI got wrong and how I fixed it: None

## Week 2.5
- Tool(s): ChatGPT
- What I asked for: Where should I put .css file? /src/App.css or inside /src/components file?
- What I kept, changed or rejected, and why: add another file /src/components/style separate .css file and .jsx file
- One thing the AI got wrong and how I fixed it: thinking it was.. 
```
import "./Header.css";
```
 so imedietly change into 
```
import "./styles/Header.css";
```

## Week 3
- Tool(s): Claude
- What I asked for: Help combining the Week 2 code with the Week 3 sheet:
  App.jsx with fetch and cart state, CartItem, CheckoutForm validation,
  vendors.json, and fixing errors.
- What I kept, changed or rejected, and why: 
    Keep: The structure with view and content, the reduce-based cart count and total, and
    Change: TODOS, read how each one works.
    Rejected: not delete .\src\components\data\vendors.js. Felt best for refernces in future.
  immutable cart updates, because they match the sheet.
- One thing the AI got wrong and how I fixed it: AI messed up every components which making the stucture of the App confusing and unreadable. To mitigate that, I start over from Week 2 to construct the stucture tidyly and easy to read. Some mistake made by AI agent itself are at line 1. useState is imported twice, which looks like import {useState,useState} from 'react'. Another duplicated around line 42-45 is 
    ```
        return () => controller.abort()
  }, [reloadKey])

    return () => controller.abort()      // <-- delete this line
  }, [reloadKey])                        // <-- delete this line (line 45, the one in the error)
  ```
  after delete one of those, it should be read and the page is working.

## Week 4
- Tool(s): Claude
- What I asked for: Help understanding the Week 4 requirements and
  writing the custom hooks (useLocalStorage, useVendors, useCart), the
  CartProvider context, the pages and the route table in App.jsx. I also
  asked for help debugging why the wrong page showed up, and for help
  with a git push that was rejected.
- What I kept, changed or rejected, and why: I kept the structure from the
  lab sheet (hooks, context, Layout with Outlet, pages), and I read through
  each file to understand how it works. It also forgot to import .css file which I able detect the problle
- One thing the AI got wrong and how I fixed it: Claude told me to tag
  react-done right after Week 3, but the Week 4 sheet says the React
  milestone is submitted after Week 4. I fixed it by checking the sheet.
  Separately, I pasted the wrong code into Header.jsx and VendorPage.jsx,
  and found it by checking each file against its name. Other than that, I tried click Vendors it got all empty which i found that it got URL wrong.

  ## Week 5
  - Tool(s): Claude
  - What I asked for: Help understanding the parts of the Lab 5 sheet I was unclear about: B2 (AuthProvider and useAuth), B3 (login and register pages) and B4 (ProtectedRoute, the route tree and the Header changes), and what each TODO needed. I als asked for help reading a console error after running the app, and how to build RegisterPage from LoginPage.
  - What I kept, changed or rejected, and why: I kept the structure from the lab sheet: AuthContext with a useAuth hook onAuthStateChanged with a cleanup in AuthProvider, a loading check before the redirect in ProtectedRoute, and cart and order wrapped in ProtectedRoute. I kept the TODO answers (returning the Firebase calls in login and logout, and navigate(goTo, { replace: true }) after login) because they match the sheet's hints, and I checked each one against how Firebase returns a Promise. I ignored the contentscript.js warnings in the console because they come from a browser extension, not my app.
  - One thing the AI got wrong and how I fixed it: The App.jsx from Claude had the imports, but I only copied the new route tree into my own file and missed them, so the console showed "AuthProvider is not defined".
  I read the error, found it pointed at App.jsx line 13, and added the missing imports for AuthProvider, LoginPage, RegisterPage and ProtectedRoute. Claude's first guess was a named versus default import mismatch, but the real cause was a missing import, which I found from the console message.

## Week 6
- Tool(s): Claude
- What I asked for: An overview of the Lab 6 sheet and the order to do it in. Help with where to import SeedPage and add its route in App.jsx. Help with the "Missing or insufficient permissions" error when seeding (the Firestore rules). Help with CartPage.jsx and the CartProvider changes. Help reading errors in useVendors.js, OrdersPage.jsx, services/orders.js and a Vite import error for useVendor.js.
- What I kept, changed or rejected, and why: I kept the structure from the lab sheet: a services layer (vendors.js, orders.js) so components never call Firebase directly, onSnapshot listeners with unsubscribe cleanups in useEffect, a batch write that creates one order per vendor, and sorting orders in JavaScript to avoid needing a Firestore index. I changed the useVendors hook so the loading and error resets happen in the reload function, not inside the effect. I ignored the contentscript.js console warnings because they come from a browser extension, not my app.
- One thing the AI got wrong and how I fixed it: The useVendors.js code Claude gave me (same as the lab sheet) called setLoading(true) and  setError(null) directly inside useEffect, and my editor flagged it with the react-hooks/set-state-in-effect lint rule. I read the rule's message,  understood that loading already starts as true and error as null, an  moved those two lines into reload(), which runs on a click. Separately, some of my own mistakes caused errors: I pasted the useVendor code into useVendors.js and missed creating useVendor.js, which gave a Vite "failed to resolve import" error and then a blank page. I fixed it by giving each hook file its own code.

## Week 7
- Tool(s): Claude
- What I asked for: An overview of the Lab 7 sheet, the order to do it in, and whether I needed to do Part A. Help merging the B1 and B2 changes into my own AuthProvider.jsx and services/vendors.js. Help with which RoleRoute the dashboard route belongs in, and where vendorOwnerUid goes in placeOrders. Help reading a lint error in useSubscription.js and a Vite import error. Help finishing the Firestore rules (TODO 4, 5 and 6) and with the steps in the Firebase console (making an account admin, re-seeding, setting my shop's ownerUid).
- What I kept, changed or rejected, and why: I kept the structure from the lab sheet: a profile document in users/{uid} that holds the role, RoleRoute for UI guarding, one useSubscription hook for every live query, and the approval flow that sets approved and the owner's role in one batch. I kept the rules drafted for the order create, vendor status update and student update and cancel, after reading them line by line: the create rule checks the shop's real owner, the vendor update uses diff().affectedKeys().hasOnly(['status']), and the student rules only apply while the order is Received. I added a separate vendor RoleRoute for /dashboard because each RoleRoute guards one role. I also added a recent/{uid} rule for my personal feature. [Add what you changed yourself, and which Playground tests you actually ran.]
- One thing the AI got wrong and how I fixed it: Claude told me to type MenuManager.jsx from the lab sheet but never gave me the code, and the file did not exist, so Vite showed "Failed to resolve import ../components/MenuManager.jsx" from DashboardPage.jsx. I read the error, saw that the file was missing, and created it. The lab sheet's useSubscription also called setLoading(true) inside useEffect, which my editor flagged with the react-hooks/set-state-in-effect rule, so I removed that line because loading already starts as true.

## Week 8
- Tool(s): Claude & ChatGPT
- What I asked for: An overview of the Lab 8 sheet and guide it, adding the memo, useCallback and useMemo changes to CartProvider, helping the problem encounters on `__tests__`. It also help reading errors such as my test files failing to parse, my vendor page showing repeated headers and footers, and the live site still showing an old build after I fixed it locally.
- What I kept, changed or rejected, and why: kept what have been structure in Lab Sheet 8, I kept CartProvider's default export because App.jsx imports it that way, even though the sheet shows a named export. I moved my feature's logic into a pure function in features.js so I could test it.
- One thing the AI got wrong and how I fixed it:  Nothing major was wrong in the AI's code this week. My own mistakes was added the wrong Layout code into MenuItemCard.jsx and swapped the two files, which made every menu item render a header and footer, and I named two test files .js instead of .jsx, so Vitest could not parse the JSX. reading the error messages and checking each file's contents. Fixed it by reading the error messages and checking each file's contents.

## Week Extra feature (not my assigned feature): Ratings and Reviews
- Source: I copied this from my feature from group project into
  `src/components/features/rating_reviews` (`ReviewForms.jsx`, `ReviewForms.css`, `VendorRating.jsx`, `VendorReview.jsx`). I wrote this module myself in the group project
- AI use: I only use my experience from the group project, AI use only at `firebase.js` because I forgot to add
```
export const db = getFirestore(app)
```
- What I changed to fit this app: import ReviewForm, VendorRating, and VendorReview on VendorPage.jsx and OrderPage.jsx.
- Known limitation: reviews are not saved in Firestore. Which mean it could not store the review form. I left it as it is because of the deadline. Everything else about it works.