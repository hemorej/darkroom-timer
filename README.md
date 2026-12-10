The Darkroom Timer
==============

A timer for film development

A quick personal tool I made over a weekend to help me time film development at home. You can find the running app [here](https://jerome-arfouche.com/darkroom).


### notes
- To run the app in development, first run `pnpm install`, then `pnpm dev`  
- For production, run `pnpm build`, and upload `/dist` to your server  
- Deployment is served by nginx directly from `/dist` — no subdirectory routing needed

### icons
- `public/favicon.svg` and `favicon.ico`: white film canister with black fill, transparent background
- `public/apple-touch-icon.png`, `icon-192.png`, `icon-512.png`: the same artwork on solid black, for home screens
- When the artwork changes, bump the `?v=` number in `index.html` and `public/site.webmanifest` so browsers fetch the new files
