# AudioMass
Free full-featured web-based audio &amp; waveform editing tool


Live: [https://audiomass.co](https://audiomass.co)

### Now with multitrack support!

AudioMass now ships with a full multitrack mode -- layer multiple tracks, drag clips around, crossfade overlaps, record onto armed channels, and bounce the whole thing back down to a single file. More details on the [about page](https://audiomass.co/about.html).

![AudioMass Multitrack](https://audiomass.co/about/multitrack.png)

---

## Getting it to Run!
1. please checkout this repo (or download it as zip)
2. navigate to it through your favorite CLI, then access the ```src``` dir
3. Run ```go run audiomass-server.go```  -  or if you do not have golang installed, you can use a simple python webserver by running ```python audiomass-server.py```
4. Navigate to [http://localhost:5055/](http://localhost:5055/) and have fun!

...



---

If you want to build the all.build.js minified file for delivery/publishing this then you can use uglify and run as:
```cat dist/wavesurfer.js dist/plugin/wavesurfer.regions.js oneup.js app.js keys.js contextmenu.js lufs.js ui-fx.js ui.js modal.js state.js engine.js actions.js drag.js recorder.js multitrack.js welcome.js fx-pg-eq.js fx-auto.js local.js id3.js lzma.js | uglifyjs -c -m -o all.build.js```

Thanks!

## Setup on Crige

This repository is a copy of https://github.com/pkalogiros/AudioMass (AudioMass), packaged so it can be added from the Crige marketplace. No build step is needed. The app is the `src` folder, and `src/index.html` is the page that is served.

Licence: MIT, includes LGPL components. The AudioMass code is MIT (see the LICENSE file). It bundles the lamejs / LAME MP3 encoder (`src/lame.js`), which is LGPL, and other libraries under BSD licences; see THIRD_PARTY_NOTICES.md. The LICENSE file starts at the MIT License text; the two lines that came before it in the original (saying the original code is MIT and pointing to the third-party notices) are kept here: AudioMass original code is licensed under the MIT License. Bundled third-party libraries keep their own licenses.
