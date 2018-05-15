```
carlos@carlos-linux-dev:~$ mkdir carlosplayground.io 
carlos@carlos-linux-dev:~$ cd carlosplayground.io/
carlos@carlos-linux-dev:~/carlosplayground.io$ ls
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase init

     ######## #### ########  ######## ########     ###     ######  ########
     ##        ##  ##     ## ##       ##     ##  ##   ##  ##       ##
     ######    ##  ########  ######   ########  #########  ######  ######
     ##        ##  ##    ##  ##       ##     ## ##     ##       ## ##
     ##       #### ##     ## ######## ########  ##     ##  ######  ########

You're about to initialize a Firebase project in this directory:

  /home/carlos/carlosplayground.io

? Which Firebase CLI features do you want to setup for this folder? Press Space 
to select features, then Enter to confirm your choices. Database: Deploy Firebas
e Realtime Database Rules, Firestore: Deploy rules and create indexes for Firest
ore, Functions: Configure and deploy Cloud Functions, Hosting: Configure and dep
loy Firebase Hosting sites, Storage: Deploy Cloud Storage security rules

=== Project Setup

First, let's associate this project directory with a Firebase project.
You can create multiple project aliases by running firebase use --add, 
but for now we'll just set up a default project.

? Select a default Firebase project for this directory: [create a new project]

=== Database Setup

Firebase Realtime Database Rules allow you to define how your data should be
structured and when your data can be read from and written to.

? What file should be used for Database Rules? database.rules.json
✔  Database Rules for undefined have been downloaded to database.rules.json.
Future modifications to database.rules.json will update Database Rules when you run
firebase deploy.

=== Firestore Setup

Firestore Security Rules allow you to define how and when to allow
requests. You can keep these rules in your project directory
and publish them with firebase deploy.

? What file should be used for Firestore Rules? firestore.rules

Firestore indexes allow you to perform complex queries while
maintaining performance that scales with the size of the result
set. You can keep index definitions in your project directory
and publish them with firebase deploy.

? What file should be used for Firestore indexes? firestore.indexes.json

=== Functions Setup

A functions directory will be created in your project with a Node.js
package pre-configured. Functions can be deployed with firebase deploy.

? What language would you like to use to write Cloud Functions? TypeScript
? Do you want to use TSLint to catch probable bugs and enforce style? Yes
✔  Wrote functions/package.json
✔  Wrote functions/tslint.json
✔  Wrote functions/tsconfig.json
✔  Wrote functions/src/index.ts
? Do you want to install dependencies with npm now? Yes

> grpc@1.11.3 install /home/carlos/carlosplayground.io/functions/node_modules/grpc
> node-pre-gyp install --fallback-to-build --library=static_library

[grpc] Success: "/home/carlos/carlosplayground.io/functions/node_modules/grpc/src/node/extension_binary/node-v59-linux-x64-glibc/grpc_node.node" is installed via remote

> protobufjs@6.8.6 postinstall /home/carlos/carlosplayground.io/functions/node_modules/google-gax/node_modules/protobufjs
> node scripts/postinstall


> protobufjs@6.8.6 postinstall /home/carlos/carlosplayground.io/functions/node_modules/google-proto-files/node_modules/protobufjs
> node scripts/postinstall


> firebase-functions@1.0.2 postinstall /home/carlos/carlosplayground.io/functions/node_modules/firebase-functions
> node ./upgrade-warning


======== WARNING! ========

This upgrade of firebase-functions contains breaking changes if you are upgrading from a version below v1.0.0.

To see a complete list of these breaking changes, please go to:

https://firebase.google.com/docs/functions/beta-v1-diff

npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN firebase-functions@1.0.2 requires a peer of firebase-admin@~5.12.0 but none is installed. You must install peer dependencies yourself.

added 527 packages in 21.464s


   ╭─────────────────────────────────────╮
   │                                     │
   │   Update available 5.6.0 → 6.0.1    │
   │     Run npm i -g npm to update      │
   │                                     │
   ╰─────────────────────────────────────╯


=== Hosting Setup

Your public directory is the folder (relative to your project directory) that
will contain Hosting assets to be uploaded with firebase deploy. If you
have a build process for your assets, use your build's output directory.

? What do you want to use as your public directory? public
? Configure as a single-page app (rewrite all urls to /index.html)? No
✔  Wrote public/404.html
✔  Wrote public/index.html

=== Storage Setup

Firebase Storage Security Rules allow you to define how and when to allow
uploads and downloads. You can keep these rules in your project directory
and publish them with firebase deploy.

? What file should be used for Storage Rules? storage.rules

i  Writing configuration info to firebase.json...
i  Writing project information to .firebaserc...

✔  Firebase initialization complete!

Project creation is only available from the Firebase Console
Please visit https://console.firebase.google.com to create a new project, then run firebase use --add
carlos@carlos-linux-dev:~/carlosplayground.io$ 
```

Project created with ID: carlosplayground

Note: firebase --add showed me projects from my work account, not the personal one I wanted to use. So first:
```
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase logout
✔  Logged out from carlos@...
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase login
? Allow Firebase to collect anonymous CLI usage and error reporting information?
 Yes

Visit this URL on any device to log in:
https://accounts.google.com/o/oauth2/auth?client_id=...

Waiting for authentication...

✔  Success! Logged in as carlos@nisupu.com
```

Then
```
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase use --add
? Which project do you want to add? carlosplayground
? What alias do you want to use for this project? (e.g. staging) development

Created alias development for carlosplayground.
Now using alias development (carlosplayground)
```