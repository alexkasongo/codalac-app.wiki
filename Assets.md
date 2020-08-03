## Styles

### Globally accessible scss/sass in component files
1.
```
npm install --save-dev node-sass sass-loader
```
2. Add scss/sass support to single file components.
```
<style lang="scss" scoped>
    /* local styles */
</style>
```

### Global css
1. Update css: in nuxt.config.js to your desired main file.
```
/*
** Global CSS
*/
  css: ['~assets/scss/app.scss'],
/*
```

### Dealing with common imports
1. To have a single source of variables, for example color variables, install the Nuxt Style Resource module.
```
npm install --save-dev @nuxtjs/style-resources
```
2. Once installed, open your nuxt.config.js file and add @nuxtjs/style-resources to your modules:
```
modules: [
    '@nuxtjs/style-resources',
]
```
3. add your Style Resources to your nuxt.config.js file.
```
modules: [],
// Globa sass object
styleResources: {
    scss: ['./assets/scss/*.scss'],
},
```
_variables will now be available in all of our components, without the need to import them in every file._

