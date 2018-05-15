```
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase deploy

=== Deploying to 'carlosplayground'...

i  deploying database, storage, firestore, functions, hosting
Running command: npm --prefix "$RESOURCE_DIR" run lint

> functions@ lint /home/carlos/carlosplayground.io/functions
> tslint --project tsconfig.json


WARNING: /home/carlos/carlosplayground.io/functions/src/index.ts[1, 13]: 'functions' is declared but its value is never read.

Running command: npm --prefix "$RESOURCE_DIR" run build

> functions@ build /home/carlos/carlosplayground.io/functions
> tsc

✔  functions: Finished running predeploy script.
i  database: checking rules syntax...
✔  database: rules syntax for database carlosplayground is valid
i  storage: checking storage.rules for compilation errors...
✔  storage: rules file storage.rules compiled successfully
i  firestore: checking firestore.rules for compilation errors...
✔  firestore: rules file firestore.rules compiled successfully
i  functions: ensuring necessary APIs are enabled...
⚠  functions: missing necessary APIs. Enabling now...
✔  functions: all necessary APIs are enabled
i  storage: uploading rules storage.rules...
i  firestore: uploading rules firestore.rules...

Error: HTTP Error: 400, Project 'carlosplayground' is not a Firestore enabled project.
```

After fixing:

```
carlos@carlos-linux-dev:~/carlosplayground.io$ firebase deploy

=== Deploying to 'carlosplayground'...

i  deploying database, storage, firestore, functions, hosting
Running command: npm --prefix "$RESOURCE_DIR" run lint

> functions@ lint /home/carlos/carlosplayground.io/functions
> tslint --project tsconfig.json


WARNING: /home/carlos/carlosplayground.io/functions/src/index.ts[1, 13]: 'functions' is declared but its value is never read.

Running command: npm --prefix "$RESOURCE_DIR" run build

> functions@ build /home/carlos/carlosplayground.io/functions
> tsc

✔  functions: Finished running predeploy script.
i  database: checking rules syntax...
✔  database: rules syntax for database carlosplayground is valid
i  storage: checking storage.rules for compilation errors...
✔  storage: rules file storage.rules compiled successfully
i  firestore: checking firestore.rules for compilation errors...
✔  firestore: rules file firestore.rules compiled successfully
i  functions: ensuring necessary APIs are enabled...
✔  functions: all necessary APIs are enabled
i  storage: uploading rules storage.rules...
i  firestore: uploading rules firestore.rules...
i  functions: preparing functions directory for uploading...
i  hosting: preparing public directory for upload...
✔  hosting: 2 files uploaded successfully
i  database: releasing rules...
✔  database: rules for database carlosplayground released successfully
✔  storage: released rules storage.rules to firebase.storage/carlosplayground.appspot.com
✔  firestore: released rules firestore.rules to cloud.firestore

✔  Deploy complete!

Project Console: https://console.firebase.google.com/project/carlosplayground/overview
Hosting URL: https://carlosplayground.firebaseapp.com
carlos@carlos-linux-dev:~/carlosplayground.io$ 
```