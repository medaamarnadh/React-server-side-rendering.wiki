To run the provided **ReactJS SSR boilerplate** in a **production environment**, you need to make some adjustments and ensure the setup is optimized for performance and security. Below are the steps to prepare and run the boilerplate for production:

### 1. **Update Webpack Config for Production**

In your `webpack.config.js`, adjust the settings to optimize the build for production, including minification and bundling optimizations.

```js
// webpack.config.js
const path = require('path');
const nodeExternals = require('webpack-node-externals');
const TerserPlugin = require('terser-webpack-plugin');

// Client (Browser) Configuration
const browserConfig = {
  mode: 'production', // Use production mode for optimizations
  entry: './src/index.js',
  output: {
    path: path.resolve(__dirname, 'public'),
    filename: 'bundle.js',
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
    ],
  },
  optimization: {
    minimize: true,
    minimizer: [new TerserPlugin()], // Minify the JS
  },
};

// Server Configuration
const serverConfig = {
  mode: 'production',
  entry: './server/server.js',
  target: 'node',
  externals: [nodeExternals()], // Exclude node_modules from server bundle
  output: {
    path: path.resolve(__dirname, 'build'),
    filename: 'server.js',
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: 'babel-loader',
      },
    ],
  },
  optimization: {
    minimize: true,
    minimizer: [new TerserPlugin()],
  },
};

module.exports = [browserConfig, serverConfig];
```

### 2. **Add Environment Variables**

In production, you may want to use environment variables for configuration. You can use packages like `dotenv` to load variables from `.env` files.

Install `dotenv`:
```bash
npm install dotenv
```

In your `server.js`, load the environment variables:

```js
// server/server.js
import 'dotenv/config';
import path from 'path';
import express from 'express';
import React from 'react';
import { renderToString } from 'react-dom/server';
import { StaticRouter } from 'react-router-dom/server';
import App from '../src/App';

const app = express();

// Serve static assets
app.use(express.static(path.resolve(__dirname, '../public')));

// SSR Route
app.get('*', (req, res) => {
  const context = {};

  const reactMarkup = renderToString(
    <StaticRouter location={req.url} context={context}>
      <App />
    </StaticRouter>
  );

  if (context.url) {
    return res.redirect(301, context.url);
  }

  const html = `
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>${process.env.APP_TITLE || 'React SSR App'}</title>
      </head>
      <body>
        <div id="root">${reactMarkup}</div>
        <script src="/bundle.js"></script>
      </body>
    </html>
  `;

  res.send(html);
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server is listening on port ${PORT}`);
});
```

### 3. **Build for Production**

Run the following commands to bundle both the server and client for production:

```bash
npm run build
```

This will create the optimized bundles for both the client and server.

### 4. **Run the Server**

Once the build is complete, run the server using the built files:

```bash
node build/server.js
```

This will start the Express server and serve the pre-rendered React application on the specified port.

### 5. **Deploy to a Hosting Provider**

To deploy your React SSR app in production, you can use hosting services like **Heroku**, **DigitalOcean**, **AWS EC2**, or **Vercel**. Here's how to deploy it to Heroku as an example:

#### **Deploy to Heroku**

1. **Install the Heroku CLI** if you haven’t already:
   ```bash
   curl https://cli-assets.heroku.com/install.sh | sh
   ```

2. **Create a `Procfile`** in the root directory to define how to start the app:
   ```Procfile
   web: node build/server.js
   ```

3. **Commit your changes** to a Git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial production commit"
   ```

4. **Create a Heroku app**:
   ```bash
   heroku create
   ```

5. **Set your environment variables** on Heroku:
   ```bash
   heroku config:set APP_TITLE="My React SSR App"
   ```

6. **Deploy to Heroku**:
   ```bash
   git push heroku master
   ```

7. **Open your app**:
   ```bash
   heroku open
   ```

Your React SSR app should now be running in production on Heroku.

### 6. **Optimizations for Production**

For a production-grade SSR app, you may want to consider the following optimizations:

1. **Caching**: Cache API responses and SSR-rendered HTML to reduce server load.
2. **Compression**: Use middleware like `compression` to gzip assets and HTML for faster load times.
   ```bash
   npm install compression
   ```

   In your `server.js`, add:
   ```js
   import compression from 'compression';
   app.use(compression());
   ```

3. **Security**: Use security middleware like `helmet` to secure HTTP headers.
   ```bash
   npm install helmet
   ```

   In your `server.js`, add:
   ```js
   import helmet from 'helmet';
   app.use(helmet());
   ```

4. **Load Balancing and Autoscaling**: Consider using **PM2** for process management, load balancing, and automatic restarts in case of failure.
   ```bash
   npm install pm2 -g
   ```

   Start your app with PM2:
   ```bash
   pm2 start build/server.js
   ```

5. **Monitoring**: Use tools like **New Relic** or **Sentry** to monitor performance and errors in production.

### 7. **Conclusion**

You now have a ReactJS SSR app using ExpressJS, optimized for production. By following these steps, you can deploy your SSR app to a production environment and ensure it runs smoothly with optimizations for performance, security, and scalability.