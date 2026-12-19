# Week 1 reflection

Answer each question in 1–3 sentences, in your own words.

1. What is the difference between building a UI imperatively (plain DOM code) and declaratively (React)?
- plain DOM must performed manually when updating browser how to change UI while React modifies and updates the DOM constantly by rendering website using update state.

2. Why must a component name start with a capital letter?
- easy for React to read and distinguish the components, while lowercase usually are HTML component.

3. What does a fragment <>...</> do, and why not just use a <div>?
- Fragment avoids creating an unnecessary <div> in the DOM. Fragment are wrapper for JSX.

4. Name one benefit of splitting the UI into small components.
- Modularity and flexibility

# Week 8 reflection

1.  List your tests (at least 3). For each: what it checks, and what bug it would catch.
- validateCheckout accepts a complete, valid order. It would catch a bug where a correct form is wrongly rejected.
- validateCheckout reports every missing field. It would catch a form that lets an empty name, mahallah or pickup time through.
- validateCheckout rejects a pickup time outside 07:00 to 22:00. It would catch a wrong boundary in the time comparison.
- MenuItemCard shows the name and the price with two decimals. It would catch a price shown as "RM 7.5".
- MenuItemCard calls onAdd with the item when Add to cart is clicked. It would catch a button that is not wired to the cart.
- MenuItemCard disables its button when sold out. It would catch customers being able to order an unavailable item.
- ProtectedRoute sends a guest to the login page and shows the page to a signed-in user. It would catch private pages being visible to guests, or logged-in users being blocked.

2. Your deployment: the steps you ran, your live URL, and one problem you hit (e.g. 404 on refresh) with its fix.
- installed firebase-tools and ran firebase login
- firebase init hosting with my existing project
- public directory dist, single-page app - YES
- Github - NO
- set the rewrite in firebase.json to send every path to index.html and added the firestore rules line
- npm run deploy
https://campuseats-2320619.web.app/
Problem:
    - the vendor page worked on localhost but the live site still showed an old broken version with repeated headers and footers. The cause was that the deployed build was older than my fix.
    - fixed it by running npm run build and npm run deploy again

3. One decision from Weeks 5–8 you would make differently now, and why.
my vendor and shop hooks open a separate Firestore listener in each page that uses them. I would use one provider at the top of the app so all pages share a single listener, which reads less data and keeps the pages consistent.