# Getting Started
- Clone the repository
- Run `npm install` from the root of the project directory to install dependencies
---
## Developing Locally
- Run `npm run dev` to fire up a development server
- You will need to preprocess SCSS files into the theme.css file as the webpack is configured to load the theme.css rather than the theme.scss file

## Build Scripts
### Production Build
- The package.json build script should have the following `"build":"next build"
- Run `npm run build`
- This creates a .next directory at the root of your project, which is the production build of the site. </br>
<br/> *reference [this page](https://nextjs.org/docs/getting-started) of the next.js docs for further information
<br/><br/>
### Static Build 
- Update the package.json file build script to `"build":"next build && next export"`
- Run `npm run build`
- Check the file system, you should now see a directory called 'out', this is the static export of the site. <br/>
<br/>*reference [this page](https://nextjs.org/docs/advanced-features/static-html-export) of the next.js docs for further information

