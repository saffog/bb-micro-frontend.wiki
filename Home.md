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

Further details about US can be found [here](https://github.com/saffog/bb-micro-frontend/wiki/User-stories)

## Architecture

The architecture of the MFs is similar to the backend services. In the next diagram, we show how we break the monolith into several components and how each component can be assigned to a specific team: 

![](https://github.com/saffog/bb-micro-frontend/blob/main/diagrams/BBArchitecture.drawio.png)

Notice in the diagram that some microfrontends can contain other microfrontends, for example personal dashboard uses marketing, so in some way personal dashboard is MF that works as host and client. This behavior is known as nested micro frontends.

## Appendix

### MFs references:

- Several definitions of micro frontend concept: [https://micro-frontends.org/](https://micro-frontends.org/)
- Some examples of micro frontends in [React](https://es.react.dev/) using [webpack](https://webpack.js.org/):
  - [What is micro frontend?](https://medium.com/@kunalznk/what-is-micro-frontend-75176334e329)
  - [Building micro frontends with React](https://medium.com/@kunalznk/building-micro-frontends-with-react-7f5a21a99825)
  - [Micro frontend integration](https://medium.com/@kunalznk/micro-frontend-integration-410f16c1a71d)
  - Implementation using Module [Federation - React Router DOM Example](https://github.com/nebarf/module-federation-react-router-dom)
  - [Webpack module federation and react-router-dom](https://stackoverflow.com/questions/70639472/webpack-module-federation-and-react-router-dom)
  - [Webpack Module federation with react router - getting query params from microfrontend module](https://stackoverflow.com/questions/75307921/webpack-module-federation-with-react-router-getting-query-params-from-microfro)
- Udemy courses of micro frontends:
  - [Microfrontends with React: A Complete Developer's Guide](https://www.udemy.com/course/microfrontend-course/)
  - [Micro-Frontend: Arquitectura de Aplicaciones Web Escalables](https://www.udemy.com/course/micro-frontend-arquitectura-de-aplicaciones-web-escalables/)
- [Tutorial: How to Implement a Micro Front-end Architecture for Your App](https://www.scalablepath.com/front-end/micro-frontends)
- [Micro Frontends With Webpack](https://www.c-sharpcorner.com/article/micro-frontends-with-webpack/)
- [Micro-frontend Architecture - A Guide to Scaling Frontend Development](https://marutitech.com/guide-to-micro-frontend-architecture/)

### Other references:

- [CSS modules](https://create-react-app.dev/docs/adding-a-css-modules-stylesheet/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Mock service worker](https://mswjs.io/docs/)
