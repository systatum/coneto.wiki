

## Pre-release Coneto
1. **Create or update components** 
   
   Add new components or modify existing ones as needed.

2. **Prepare exports** 
    
   Ensure your component is properly exported in `package.json` using `generate-export.cjs`. You may also include additional files or tools within this setup if required.

3. **Generate exports** 
  
   Run the following command to prepare your exports:
   ```bash
   pnpm prepare
   ```

4. **Test your components**
  
   Verify that everything works as expected:
   - Run E2E or unit tests
   - Manual testing (requires Cypress installed: `./node_modules/.bin/cypress install`):
  `pnpm test-open`
   - Automated testing:
  `pnpm test-run` or `pnpm test-run-component`

5. **Lint your code**
   
   Double-check code quality:
   ```bash
   pnpm lint
   ```

6. **Build your project** 
   
   Double-check code quality:
   ```bash
   pnpm lint
   ```

7. **Publish or test locally**
   
   You can now `publish to npm` or `test the package locally` in another project.

## Using locally in your project

1. Build before usage
   Always build the project before using it locally:
   ```tsx
   pnpm build
   ```

2. **Update dependency path**
   
   In your target project, update the dependency to point to your local version:
   ```bash
   @systatum/coneto: "file:./../coneto"
   ```

3. Install dependencies

   Reinstall dependencies in your project:
   ```bash
   npm install | (or use your preferred package manager)
   ```

4. **Start development**

   Run your project and test the integration in your local environment.

## Publishing / Releasing to npm

To publish Coneto to npm, follow these steps:

1. Ensure you are logged in to npm

   ```bash
   npm login
   ```

2. Update the version number in `package.json`

3. Build the package to check the newest component to release (if necessary):

   ```bash
   pnpm build
   ```

4. Publish to npm

   ```bash
   npm publish --access public
   ```

    :warning: Always publish from a release tag!

5. Verify the release using **2FA** on npmjs (if enabled):

   - When you run `npm publish --access public`, npm will prompt you to enter the **one-time code** from your authenticator app.
   - Enter the code to complete the release.