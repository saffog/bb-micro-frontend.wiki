# Project Structure
## Approach
## Atomic Design
Atomic design is a methodology for creating design systems developed by Brad Frost. It provides a way to break down interfaces into basic building blocks called “atoms.”

These simple UI atoms can then be combined into more complex reusable components.

## Graphic Representation
![image](https://github.com/saffog/bb-micro-frontend/assets/44537183/51be1a29-1501-4f06-affa-2011c752e862)
Extracted from: https://www.justinmind.com/blog/atomic-design/?fb_ref=270cc0355dae4ba1a86ba3136c80772e-Twitter

## Following the approach for our purposes.
To follow the modern web development standard, we will take the "Atomic Model" as main architectural style to build our projects.

Each component has own folder with it name, and inside of it each one will contain two files.

- index.tsx: It refers to the main code that build all the component logic
- index.css: It refers to the styles of the component.

## Description
### Atoms
it refers to little building blocks of matter, like buttons, icons, text area, spinner, so on.
- **atoms**
  - button
    - index.tsx
    - index.css
  - icon
    - index.tsx
    - index.css

### Molecules
Grouping atoms together, such as combining a button, input and form label to build functionality.
- **molecules**
  - Search-container
    - index.tsx
    - index.css
  - User-input
    - index.tsx
    - index.css
  - Password-input
    - index.tsx
    - index.css

### Organisms
Combining molecules together to form organisms that make up a distinct section of an interface (i.e. navigation bar)
- **organisms**
  - Navigation Bar
    - index.tsx
    - index.css
  - Login Container
    - index.tsx
    - index.css
  - Dashboard
    - index.tsx
    - index.css

### Templates
Consisting mostly of groups of organisms to form a page — where clients can see a final design in place.
- **templates**
  - Modal
    - index.tsx
    - index.css

### Pages
An ecosystem that views different template renders. We can create multiple ecosystems into a single environment — the application.
**For our case, just is needed create a single page, it will build the main content of the MicroFrontend**
- pages
    - Main
        - index.tsx
        - styles.css

The components described above are the main ones to follow in atomic design in our project, however there are more important components that a react project has in itself.

- constants : Contains all the contansts of each component or context in a separated react module
    - status.constant.tsx
- hooks : Contains all hooks needed to add behaviour to our components.
    - useClient.tsx
    - useLogin.tsx
    - useModal.tsx
- interfaces : Contains all the models needed for our components.
    - User.interface.ts
    - Request.interface.ts
    - Response.interface.ts
- context : Contains the context component
    - app.context.tsx
- services : Contains all the services that are in charge request to extenal apis or web services.
    - api.service.tsx
    - login-ms.service.tsx
    - dashboard-ms.service.tsx

## MicroFrontend Structure

- src
    - Components
        - atoms
            - button
                - index.tsx
                - index.css
            - icon
                - index.tsx
                - index.css
            - input-textarea
                - index.tsx
                - index.css
            - loading-spinner
                - index.tsx
                - index.css
            - label
                - index.tsx
                - index.css
            - input-search
                - index.tsx
                - index.css
        - molecules
            - Search-container
                - index.tsx
                - index.css
            - User-input
                - index.tsx
                - index.css
            - Password-input
                - index.tsx
                - index.css
        - organisms
            - Navigation Bar
                - index.tsx
                - index.css
            - Footer
                - index.tsx
                - index.css
            - Header
                - index.tsx
                - index.css
            - Body
                - index.tsx
                - index.css
            - Login Container
                - index.tsx
                - index.css
            - Dashboard
                - index.tsx
                - index.css
        - templates
            - Modal
                - index.tsx
                - index.css
        - pages
            - Main
                - index.tsx
                - styles.css
        - constants
            - status.constant.tsx
        - hooks
            - useClient.tsx
            - useLogin.tsx
            - useModal.tsx
        - interfaces
            - User.interface.ts
            - Request.interface.ts
            - Response.interface.ts
            
        - context
            - app.context.tsx
        - services
            - api.service.tsx
            - login-ms.service.tsx
            - dashboard-ms.service.tsx
    - index.tsx
    - index.css
- webpack.config.js
- package.json


References: 
- [Atomic Design React](https://medium.com/@janelle.wg/atomic-design-pattern-how-to-structure-your-react-application-2bb4d9ca5f97) 
- [A Guide of Atomic Design with React Components] (https://dev.to/scofieldidehen/a-guide-to-atomic-design-with-react-components-34k1)
- [The guide of Atomic Design in UX] (https://www.justinmind.com/blog/atomic-design/?fb_ref=270cc0355dae4ba1a86ba3136c80772e-Twitter)