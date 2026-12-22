# Math Test for Kids

A small React app that generates arithmetic practice problems for children. It includes first- and third-grade modes, addition, subtraction, multiplication, division, and mixed operations, with a new set of problems available after reloading the page.

## Requirements

- Node.js
- npm (included with Node.js)

## Run locally

1. Clone the repository and open its directory:

   ```sh
   git clone https://github.com/caxkal/math_test_for_kids.git
   cd math_test_for_kids
   ```

2. Install the dependencies:

   ```sh
   npm install
   ```

3. Start the development server:

   ```sh
   npm start
   ```

   The app will open at [http://localhost:3000](http://localhost:3000). If it does not open automatically, visit that address in your browser. The development server reloads the page when source files change.

If `react-scripts` is missing or npm reports an AJV dependency error, run
`npm install --legacy-peer-deps=false` and try `npm start` again. Avoid using
`npm audit fix --force` without reviewing its proposed changes: it can replace
`react-scripts` with an incompatible version.

## Use the app

- Choose **1st Grade** or **3rd Grade**.
- Choose **Add**, **Sub**, **Mult**, **Div**, or **Mixed** from the operation menu.
- Solve the generated problems. The page displays three columns of ten problems each.
- Reload the page or select **Next** for another set.

**Current limitation:** The **Check** button is disabled, so answers cannot currently be submitted for checking.

## Other commands

```sh
npm test       # Run the tests in interactive watch mode
npm run build  # Create an optimized production build in build/
```

The production build can be served by a static web server. `npm start` is intended for local development, not production hosting.

## Project structure

- `src/components/` contains the React app and its exercise components.
- `src/utils/assets/` contains the background images used by the app.
- `public/` contains the HTML template and static app metadata.
