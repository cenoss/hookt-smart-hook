# hookt smart hook

A 3D concept model of the hookt smart hook: a double-action scaffold snap hook with a sensor pod that checks whether the gate is closed and the lock is engaged.

**Live page:** https://cenoss.github.io/hookt-smart-hook/

## What you can do on the page

- Turn and zoom the model.
- Step through four states: closed and locked, lock released, gate open, gate jammed.
- Look inside the sensor pod, or pull it apart.

## How it is built

The whole page is one file, `index.html`. It loads [three.js](https://threejs.org/) r187 from jsDelivr and the Barlow typefaces from Google Fonts, so it needs an internet connection. There is no build step.

To run it on your own computer, serve this folder with any static file server and open the address it prints:

```
python3 -m http.server
```

## Status

This is a concept model. The hook's sizes follow a typical forged steel scaffold hook: about 244 mm long and 130 mm wide, with a gate opening near 65 mm and a 25 mm eye. The sensor pod has not been engineered, tested or certified.
