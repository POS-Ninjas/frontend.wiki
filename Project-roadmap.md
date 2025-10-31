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

- products (list, add, edit)

- category (list, add, edit)

- sale (list, add, edit)
- view sale item (modal)

- purchase (list, add, edit)
- view purchase item (modal)

- transaction (add, edit) -- covers other types such as returns, refunds, ...

- customers (list, add, edit)

- user roles (list, add, edit)

- users (list, add, edit) -- users are store employees

- suppliers (list, add, edit)

- payments (list, add, edit??)

- reports (list, add)

- view audit trail

- store settings
