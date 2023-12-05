# Micro Frontend Building Code Block
## Objetive

The idea is to create [micro frontend concept](https://micro-frontends.org/) code building block that fulfills the next criteria:

- Reusable, the code building block should be reusable
- Saleable, the cbb in an hypothetical scenario should be seleable
- Demonstrable, the cbb should be demonstrable 

## Context

In order to accomplish a micro frontend example we decided to build a web application for a hypothetical financial institution that their operations are managed in Spanish language. This financial company has three big actors:

- Prospective customers
- Real clients

Real clients are divided based on their needings:
- Personal client, it is an individual person who wants to access to financial services, such as bank account, credits or investments.
- Company client, it is a company entity, who wants to access to financial services such as company credits, investments, corporate accounts, etc.

For this company, we've identified the next **required functionalities**:

- For any customers (prospective or real), they should access to the company home page and view different data such as:
  - real client section to access financial services.
  - About financial company
  - Financial available products
  - Contact data
- For real clients, they should access, review, contract and manage the available financial services based. For this purpose this clients should:
  - Sign-in, sign-out, register or recover client account
  - Access to a page that provides available options.
  - Access to a page to review a client dashboard.

## User stories

Based on the required functionalities, we created the next user stories:

- US01: Landing page
- US02: Personal client login ideal access
- US03: Company client login ideal access
- US04: Internet Banking menu frame
- US05: Personal client dashboard
- US06: Company client dashboard

Further details about US can be found [here]()

## Architecture

The architecture of the MFs is pretty much similar to the backend services. In the next diagram: 

![](https://github.com/saffog/bb-micro-frontend/blob/main/diagrams/BBArchitecture.drawio.png)


## Appendix

### Useful references

- Several definitions of micro frontend concept: [https://micro-frontends.org/](https://micro-frontends.org/)
- Some examples of micro frontends in [React](https://es.react.dev/) using [webpack](https://webpack.js.org/).
- Udemy courses of micro frontends:
  - course 1
  - course 2