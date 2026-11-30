# hookt smart hook

A 3D concept model of the hookt smart hook: a double-action scaffold snap hook with a sensor pod that checks whether the gate is closed and the lock is engaged.

**Live page:** https://cenoss.github.io/hookt-smart-hook/

## What you can do on the page

- Turn and zoom the model.
- Step through six situations: hooked and locked, lock released, gate open, gate jammed, dangling, and lying on the floor.
- Watch the pod's four readings change: distance sensor, gate, lock and motion sensor.
- Look inside the sensor pod, or pull it apart.

## How the pod decides

- The distance sensor looks up into the hook from the top of the pod. A tube in the hook shortens its reading from about 140 mm to about 90 mm.
- The hook counts as hooked only when something is inside it, the gate is closed and the lock is engaged.
- The motion sensor feels which way is down and whether the hook is moving. That tells a dangling hook from one left lying flat.

## How it is built

The whole page is one file, `index.html`. It loads [three.js](https://threejs.org/) r187 from jsDelivr and the Barlow typefaces from Google Fonts, so it needs an internet connection. There is no build step.

To run it on your own computer, serve this folder with any static file server and open the address it prints:

```
python3 -m http.server
```

## Status

This is a concept model. The hook's sizes follow a typical forged steel scaffold hook: about 244 mm long and 130 mm wide, with a gate opening near 65 mm and a 25 mm eye. The sensor pod has not been engineered, tested or certified.
