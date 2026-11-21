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
