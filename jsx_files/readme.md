# Interactive jsx documents

The interactive jsx documents are the basis for the HTML files in the root folder. The `.jsx` source files are not in this repository; the HTML files in the root are the viewable output. You first generate an interactive jsx visualization with Claude, then ask Claude to convert it into HTML for easier viewing.

A dev server is also convenient: it generates the HTML pages instantly for viewing.

## How to view the jsx files in a dev server

Follow these steps in order:

* Install Vite (presenting layer):

    ```bash
    cd your-folder
    npm create vite@latest . -- --template react
    npm install
    npm install d3
    ```
* Copy the jsx files into the src/ folder:
  ```bash
    cp *.jsx src/
  ```
* Optionally, edit src/App.jsx to show different jsx files:
  ```jsx
  // add jsx files here and import them, then add them to the views object below

  import ValueChain from './cannabis_value_chain_DE'
  import WorldMap from './cannabis_world_map'

  const views = {
    WorldMap: <WorldMap />,
    ValueChain: <ValueChain />,
  }
  ```
* Run the dev server and open localhost in your browser:
    ```bash
    npm run dev
    ```
