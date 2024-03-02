
## Welcome to the tailwind-quickstart wiki!
This guide will walk you through setting up Webpack with Tailwind CSS for your project.

### 1. Create your package.json

```bash
npm init -y
```

### 2. Create your src folder

Create a folder called `src` and add an empty `index.js` file. This is where your compiled code will go.

### 3. Install Tailwind

```bash
npm i -D tailwindcss
```

### 4. Install Webpack & Loaders

```bash
npm i -D webpack webpack-cli webpack-dev-server style-loader css-loader postcss postcss-loader postcss-preset-env
```

### 5. Create webpack.config.js

In the root directory, create `webpack.config.js` and add the following configuration:

```javascript
const path = require('path');

module.exports = {
  mode: 'development',
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
  },
  devServer: {
    static: {
      directory: path.resolve(__dirname, 'dist'),
    },
    port: 3000,
    open: true,
    hot: true,
    compress: true,
    historyApiFallback: true,
  },
  module: {
    rules: [
      {
        test: /\.css$/i,
        include: path.resolve(__dirname, 'src'),
        use: ['style-loader', 'css-loader', 'postcss-loader'],
      },
    ],
  },
};
```

### 6. Add Tailwind Directives

Create a `styles.css` in your `src` folder and add the following lines:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### 7. Tailwind Config File

Generate `tailwind.config.js` file and add the following configuration:

```javascript
module.exports = {
  content: ['./dist/*.html'],
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
};
```

### 8. PostCSS Config File

Create a `postcss.config.js` in the root directory and add the following:

```javascript
const tailwindcss = require('tailwindcss');
module.exports = {
  plugins: [
    'postcss-preset-env',
    tailwindcss
  ],
};
```

### 9. Update src/index.js

Add the following line to your `src/index.js` file:

```javascript
import './styles.css';
```

### 10. Create dist/index.html

Create a `dist/index.html` file and add the following content:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>:: Tailwind Quickstart ::</title>
  </head>
  <body>
    <h1 class="text-4">Tailwind Quickstart</h1>
    <script src="bundle.js"></script>
  </body>
</html>
```

### 11. Add scripts to package.json

Update your `package.json` file with the following scripts:

```json
"scripts": {
    "dev": "webpack serve",
    "build": "webpack",
    "test": "echo \"Error: no test specified\" && exit 1"
},
```

### 12. Create .gitignore file:

```
# Ignore the node_modules folder
node_modules/

# Ignore the package-lock.json file
package-lock.json

# Ignore all files within the dist folder except index.html
dist/*
!dist/index.html
```

###Additional Note for Dynamically Adding Styles:**

If you encounter issues with dynamically adding styles, you can adjust the Tailwind CSS configuration to include JavaScript files alongside HTML files for dynamic styling. Update the `tailwind.config.js` file as follows:

```javascript
module.exports = {
  content: ['./dist/*.{html,js}'],
  theme: {
    extend: {},
  },
  variants: {
    extend: {},
  },
  plugins: [],
};
```

With this configuration (`content: ['./dist/*.{html,js}']`), Tailwind will watch both HTML and JavaScript files in the `dist` directory for changes and apply styles accordingly. 

However, ensure that when you initially compile your source code, the `bundle.js` file exists, as Tailwind won't be able to apply styles if it's absent during the first compilation. If you compile twice, the `bundle.js` file will be present, allowing Tailwind to apply styles successfully.

### Running Your App

To build once and create your `dist/bundle.js` file, run:

```bash
npm run build
```

To run your webpack server:

```bash
npm run dev
```

You now have Webpack setup along with Tailwind CSS for your project.

---

**Note:** If you encounter any issues or have questions, feel free to refer to the comments or reach out for assistance.