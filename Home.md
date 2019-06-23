## Steps for setup
### install angular cli
- `$npm i -g @angular/cli`
### create Angular app
- `$ng new [app name]`
- `$cd [app name]`
### connect to remote
- `$git remote add [remote address]`
- `$git push origin master`
### [add material ui](https://material.angular.io/guide/getting-started)
- `npm install --save @angular/material @angular/cdk @angular/animations`
- `$ng add @angular/material`
  - choose color
  - Set up HammerJS for gesture recognition > Y
  - Set up browser animations for Angular Material? > Y
### add new project in firebase console
- Database
- Authentication
  - select method and save
- Storage
### install firebase
- `ng add @angular/fire`
  - connect to google account
  - paste authorization code in terminal
  - add firebase to your web app
  - `npm i -g firebase-tools`
  - copy paste firebase SDK snippet in `src/environments.ts` & `environments.prod.ts`
### add firebase in app
- in `app.module.ts`
```
import { AngularFireModule } from '@angular/fire'
import { AngularFirestoreModule } from '@angular/fire/firestore';
import { AngularFireStorageModule } from '@angular/fire/storage';
import { AngularFireAuthModule } from '@angular/fire/auth';
import { environment } from '../environments/environment'

@ngModule({ 
  imports: [ 
     AngularFireModule.initializeApp(environment.firebase),
     AngularFirestoreModule,
     AngularFireStorageModule,
     AngularFireAuthModule
]}
```
### install capacitor
- `npm install --save @capacitor/core @capacitor/cli`
- `npx cap init`
  - App name
  - App paakage ID > com.drink.code
- in `capacitor.config.json`
  ```
  {
    "appName" : "[appName]" (name from angular.json),
    "webDir" : "dist/[appName(=hackathon-wwf)]"
  }
  ```
- `ng build --prod`
- `npx cap add android`
- `firebase deploy --project [projectID(=drink-code)]`

## [Angular Naming Convention](https://angular.io/guide/styleguide#naming)
- files / selector : rebab-case
- classes / interfaces : PascalCase
- `*` : camelCase

## git workflow
in `feature/..`
```
git fetch origin develop
git rebase origin/develop
```
after PR merged
in `develop`
```
git fetch origin develop
git rebase origin/develop
```
after solving conflicts
```
git rebase --continue
```
## testing on android phone
```
ng build --prod
npm sync
```