# Welcome to the mentalmate wiki!

## Setting up development

This site uses [Node.js](https://nodejs.org/en/) version `9.9.0`. Make sure it's installed on your system before setting up your machine for development.

### Installing site dependencies

There are two main modules for the site: [server](https://github.com/CraigH2013/mentalmate/tree/master/server) and [client](https://github.com/CraigH2013/mentalmate/tree/master/client). They don't share dependencies, linting rules, etc. This means that two installs must be made. Navigate to their respective folders and run `npm install`.

### Building the CSS

The site uses [Bulma](https://bulma.io/) as its CSS framework. To customize the theme we use the [mystyles.scss](https://github.com/CraigH2013/mentalmate/blob/master/client/theme/mystyles.scss) file and preprocess the styles into a public folder that the server will use for its static assets.

You will need to make sure the [Sass CLI](https://sass-lang.com/install) is installed on your machine and you have installed the site's dependencies.

Once you have installed the CLI, open a terminal or command prompt and navigate to the [theme](https://github.com/CraigH2013/mentalmate/tree/master/client/theme) folder in the client module. Once you are in the correct folder, run the Sass preprocessor and output the CSS into the [public/css](https://github.com/CraigH2013/mentalmate/tree/master/server/public/css) folder in the server module.

```bash
$ sass --sourcemap=none --watch mystyles.scss:../../server/public/css/bulma.css
```

> If you get any errors, you may not have installed the site dependencies. You should have an untracked `node_modules` folder in both the server and client modules.

### Bundling the JavaScript

Bundling is really easy thanks to [webpack](https://webpack.js.org/). Make sure the site dependencies are installed, navigate into the [client](https://github.com/CraigH2013/mentalmate/tree/master/client) module, and run `npm run dev`. This will put the JavaScript files in the [public/js](https://github.com/CraigH2013/mentalmate/tree/master/server/public/js) folder.