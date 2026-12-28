# Personalsite

Ricardo's personal website: an Angular 13 app (generated with [Angular CLI](https://github.com/angular/angular-cli) 13.3.4) served by Firebase Hosting, project `personalwebsite-28065` (`https://personalwebsite-28065.web.app`).

## Development server

Run `npm start` (`ng serve --ssl true`) for a dev server and open `https://localhost:4200/`. The app reloads when you change a source file.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

`npm run build` is the production build. It runs two steps:

1. `npm run config` (`src/environments/generate-keys.ts`) writes `src/environments/environment.prod.ts` from the `FIREBASE_*` environment variables listed under [Deploy](#deploy).
2. `ng build --prod` writes the site to `dist/personalsite`, the folder `firebase.json` serves.

Do not deploy the output of a plain `ng build`. Without step 1 the site is built with an empty Firebase config, so sign-in, Firestore and Storage do not work.

## Running unit tests

Run `ng test` for watch mode, or `npm run prod-test` for a single run in headless Chrome (a local Chrome or Chromium must be installed).

## Lint

Run `npm run lint`.

## Deploy

There is no CI. GitHub Actions does not run on this repository (Actions billing is permanently off, by Ricardo's decision). The two workflows in `.github/workflows` (`firebase-hosting-merge.yml` and `firebase-hosting-pull-request.yml`) are kept only as a reference for the build steps. They do not run, and merging to `master` does not deploy anything. Deploy from a local machine:

1. **Install** with Node.js 16 or newer (the build was checked on Node 24 on 2026-12-28): `npm ci`.
2. **Set the Firebase web config.** Take the values from the Firebase console, project `personalwebsite-28065`, *Project settings → General → Your apps → Web app → SDK setup and configuration*. Never commit them.

   ```bash
   export FIREBASE_API_KEY=...             # apiKey
   export FIREBASE_AUTH_DOMAIN=...         # authDomain
   export FIREBASE_AUTH_DATABASE_URL=...   # databaseURL
   export FIREBASE_AUTH_PROJECT_ID=...     # projectId
   export FIREBASE_STORAGE_BUCKET=...      # storageBucket
   export FIREBASE_MESSAGING_SENDER_ID=... # messagingSenderId
   export FIREBASE_API_ID=...              # appId
   export FIREBASE_MEASUREMENT_ID=...      # measurementId
   ```

3. **Validate and build:**

   ```bash
   npm run lint
   npm run prod-test
   npm run build
   ```

4. **Log in to Firebase** once per machine. The account needs deploy rights on `personalwebsite-28065`:

   ```bash
   npx firebase-tools login
   ```

5. **Optional preview.** This deploys to a temporary preview channel that expires after 7 days. The live site is not changed:

   ```bash
   npx firebase-tools hosting:channel:deploy preview --project personalwebsite-28065 --expires 7d
   ```

6. **Deploy live:**

   ```bash
   npx firebase-tools deploy --only hosting --project personalwebsite-28065
   ```

7. **Verify** that `https://personalwebsite-28065.web.app` loads and that its `index.html` references the new `main.<hash>.js` from `dist/personalsite`:

   ```bash
   curl -sI https://personalwebsite-28065.web.app | grep -i last-modified
   ```

8. **Clean up.** `npm run build` overwrote the tracked file `src/environments/environment.prod.ts` with the real keys. Restore it so the keys are never committed:

   ```bash
   git checkout -- src/environments/environment.prod.ts
   ```

**Rollback:** in the Firebase console, open *Hosting → Release history*, choose the previous release and select *Rollback*. You can also check out the earlier commit and repeat steps 3 to 8.

The `gh-pages` branch holds an old GitHub Pages build from 2020 and is not used.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
