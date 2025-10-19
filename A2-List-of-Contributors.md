Andrew Jeon (ajeo563) - [Seungman6725](https://github.com/ajeon6725)
- Populated MongoDB Database
- Added viewCount functionality to products
- Created ProductDetails component
- Created product detail pages and routes

Caleb Jung (cjun818) - [Cj5822](https://github.com/Cj5822)
- Add comprehensive cart page component with item listing, quantity controls, and order summary.
- Create index file for cleaner cart component imports.
- Create cart page route that renders the CartPage component, making the cart accessible at /cart URL.
- Import and add CartProvider to root layout to enable global cart state access throughout the application.
- Change cart button link from /not-implemented to /cart and Import and use useCart hook to get cart item count.
- Add functional "Add to Cart" button to book details, Import useCart hook and useRouter.
- Add React Context API for managing shopping cart state across the application.
- Refactor navbar file to improve maintainability and readability.

Eddie Kim (hkim807) - [hkim807](https://github.com/hkim807)
- Built authentication procedure with signup, signin, and logout using MongoDB, JWTs, bcrypt, and HTTP-only cookies.
- Designed secure API routes for user auth, cart, and orders, including /auth/me, /cart, and /orders.
- Extended the User model to persist cart items and created an Order schema for confirmed purchases.
- Implemented a cart and checkout workflow with server-side persistence, order confirmation, and cart reset on sign-out.
- Updated frontend pages and components (Sign-in, Navbar, Cart, Checkout, Account) to integrate authentication and order history.
- Tested full auth–cart integration, verifying cookie handling, protected routes, and persistent user data across sessions.

Jaeha Chang (jcha513) - [jcha513](https://github.com/jcha513)
- Added maximum and minimum price range filter in the filter side bar
- Refactored filter side page class due to repetitive code

Kevin Kim (kkim985) - [kkim985](https://github.com/kkim985)
- Added breadcrumbs navigation functionality and can navigate to the page when clicked
- Refactored Footer.tsx for better readability and reduce repetition

Lucas Jung (ljun123) - [lucasjung2004](https://github.com/lucasjung2004)
- Created results page for notebooks & pads, writing supplies and other
- Added breadcrumbs for notebooks and pads, writing supplies and other
- Created a script to populate the database with dummy data
- Refactored productResultsUtils.ts file for better readability and reduce repetition

