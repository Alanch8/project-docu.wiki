There are many ways to install bootstrap in Angular.

You can do it with CDN or with a module package like Npm or Yarn.

However, there are different packages and ways to do it.

Also each way has its own configuration.

Therefore, I have decided that the best way to install it in a new project is using the npm [ng-bootstrap](https://www.npmjs.com/package/@ng-bootstrap/ng-bootstrap) library.

```bash
npm i @ng-bootstrap/ng-bootstrap
```
Add the following scripts into angular.json file:

```json
"styles": [
 "node_modules/bootstrap/dist/css/bootstrap.min.css",
 "src/styles.scss",
],
"scripts": [
 "node_modules/jquery/dist/jquery.min.js",
 "node_modules/@popperjs/core/dist/umd/popper.min.js",
 "node_modules/bootstrap/dist/js/bootstrap.min.js"
]
```

A quick and easy way to test if the installation has been successful is to create a red test button in the app.component.html

```typescript
<router-outlet></router-outlet>
<button class="btn btn-danger">Try button</button>
```