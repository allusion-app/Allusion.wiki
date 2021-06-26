The layout of images in the gallery is computed in a module written in Rust, compiled to WebAssembly. This provides fast performance and flexibility. The layout is passed onto a virtualized renderer which only renders images visible in the viewport.

We make use of the image resolutions stored in the database to recompute the entire layout whenever the active list of images or the viewport dimensions change. Even for thousands of images, this can be performed in less than a millisecond.

TODO: Explain how the component works and the WASM module.