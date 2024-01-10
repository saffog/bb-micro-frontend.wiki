# Mock Service Worker (MSW)

Mock Service Worker (MSW) is a powerful library for mocking HTTP requests in your development environment, especially useful for testing purposes. It allows you to intercept and simulate API calls, providing controlled responses without the need for an actual server.

### Features:

- **Request Interception:** Intercept and mock HTTP requests made by your application.
- **Response Simulation:** Simulate various scenarios by defining custom responses for different API routes.
- **Testing Support:** Seamlessly integrates with testing libraries like Jest, Mocha, and others, enabling consistent and reliable testing.
- **Realistic Mocking:** Mimic server behavior, ensuring your application interacts with mocked services as it would with a real backend.

## Installing MSW:

Install MSW as a dependency by running the following command in your project:

   ```bash
   npm install msw --save-dev

   ```
Then, using the following command: ``npx msw init <PUBLIC_DIR>`` we will generate an MSW script that will be responsible for intercepting requests at the browser level.

example:
   ```bash
   npx msw init ./public
   ````
The MSW CLI allows us to generate the next JavaScript file.

![image](https://github.com/saffog/bb-micro-frontend/assets/22448282/60f8b892-02ac-462b-8b81-12b670b37afc)


## Define Mock Handler AP

1. **Create the `mocks` folder::**
   In your `src` directory, create a folder named `mocks`.

2. **Create the `handlers.ts` file::**
   Within the `mocks` folder, create a TypeScript file named `handlers.ts`. This file will contain the logic to simulate responses for your mock APIs.

3. **Add simulation logic:** We will add the following logic for a GET request. The URL for this endpoint will be ``localhost:<PORT>/user``.


   ```typescript

   // src/mocks/handlers.ts

   import { http, HttpResponse } from 'msw'

   // For a GET request

   export const handlers = [
     http.get('/user', ({ request }) => {
       return HttpResponse.json({ name: 'John' })
     }),
   ];

   ```
   This mock API will return the following JSON object: ``{ name: 'John' }``.

   Implementation for a API mock of type POST.

   ```typescript

   http.post('/login', async ({ request }) => {
    const body = await request.json();

    if (body.email === 'test@gmail.com' && body.password === '123456') {
      return HttpResponse.json(
        {userId: 1, userProfile: 'personal'},
        { status: 201 });
    }

    return new HttpResponse(null, {
      status: 401,
      statusText: 'Failed to authenticate!'
    });
   })

## Create the MSW Browser Configuration

1. **Create the `browser.ts` file:**
Add the following code to your src/mocks/browser.js file to set up MSW in the browser:

   ```typescript

   // src/mocks/browser.js

   import { setupWorker } from 'msw/browser';
   import { handlers } from './handlers';

   export const worker = setupWorker(...handlers);
   ```
2. **Starting our Mock server:**
We need to start the worker by calling worker.start(), which will register and activate the Service Worker. We also only want to enable API mocking in development so our production traffic is unaffected.
   
   ```typescript
   
   const deferRender = async () => {
     if (process.env.NODE_ENV !== 'development') return;
     const { worker } = await import('./mocks/browser');
   
     return worker.start();
   };
   
   const root = ReactDOM.createRoot(document.getElementById('root')!);
   
   deferRender().then(() => {
     root.render(
       <React.StrictMode>
         <App />
       </React.StrictMode>
     );
   });
   ```

# Encapsulamiento de estilos con CSS y Tailwind

## Main Strategies

### Shadow DOM:

- Use Shadow DOM to encapsulate styles and HTML structures within each microfrontend.
- Each microfrontend could expose a clean interface through its Shadow DOM, allowing styles to remain isolated.
- Note that support for Shadow DOM may vary between browsers.

### CSS-in-JS:

- Use CSS-in-JS libraries (such as Styled Components, Emotion, or JSS) to encapsulate styles at the component level.
- Each microfrontend can manage its styles within its own context, avoiding conflicts with other microfrontends.

### Unique Class Names:

- Ensure that all CSS classes in each microfrontend have unique names.
- You can use specific naming conventions or tools like PostCSS with CSS modules to automatically generate unique class names.


## Style encapsulation implementation

This proyect shows a way to fully isolate CSS from leaking between the host and remote applications using a [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_shadow_DOM) wrapper. Basically a Web Component renders a piece of HTML within a web document which contains its own isolated DOM.

1. Render the remote app inside a Shadow DOM container

The container will isolate the CSS rules in the remote app from leaking into the host app. Web Components use the same technique.

2. Put an element with style all: initial; around the Shadow DOM container.

By default the styles inside the Shadow DOM will inherit those coming from the Light DOM. The `all: initial` rule stops this inheritance and isolates the remote app from the host's CSS.

3. Configure the style loader of the remote app to inject styles inside the Shadow.

By default the Webpack style-loader will inject CSS in `<style>`tags into the`<head>` ofthedocument. In the project a custom function is passed to the style-loader in the Webpack config of the remote app. It can run in two modes. When the remote app is embedded into the host it injects the CSS into the Shadow DOM container instead of injecting them into the <head>. When the remote app is running standalone the style-loader will work as normal and will inject into the <head>.


## Important Notes

* When working with Tailwind CSS and aiming to implement style isolation in a project, abstracting predefined Tailwind classes can be a useful practice. The main reason behind this is that, by abstracting classes, you can control and customize styles more specifically, avoiding conflicts, and enhancing modularity. In this case, we will use Tailwind's style modularization so that the styleLoader.js file can determine how styles will be inserted and handled.

* It's also important to consider that the style isolation technique used in the project has an implementation drawback when used in nested microfrontends. This is because the style loader implemented at the first level of microfrontend nesting lacks the ability to obtain compiled styles from microfrontends nested at a deeper level.

## References
- https://github.com/module-federation/module-federation-examples/blob/master/css-isolation/README.md

