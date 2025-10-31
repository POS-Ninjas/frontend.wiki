***Project Roadmap***


This page contains brainstorming notes on the direction of the frontend.


UI Reference: https://templates.iqonic.design/posdash/html/backend/page-list-users.html


The frontend framework is Nuxt. State management is with Pinia.


Auth pages will have a simple single column layout. The app main pages would have a sidebar (for vavigation) and one content section.
Pages will generally have a table view (with pagination). Optionally, we can extend with list/cards or some other view. Deletions will be done with a modal.

Pages to build:

- landing page
  - POS features (eVAT built-in, reports, reliability, simplicity)


- authentication (login, signup, change password)


- dashboard

- list products
- add product
- edit product


- list category
- add category (modal)
- edit category (modal)


- list sale
- add sale
- edit sale
- view sale item (modal)


- list purchase
- add purchase
- edit purchase
- view purchase item (modal)


- add transaction (covers other types such as returns, refunds, ...)
- edit transaction


- list customers
- add customers
- edit customers


- list user roles
- add user roles
- edit user roles


- list users (store employees)
- add users
- edit users


- list suppliers
- add suppliers
- edit suppliers

- list payments
- add payments
- edit payments ??


- list reports
- add reports


- view audit trail


- store settings
