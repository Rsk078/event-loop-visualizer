# Event loop visualizer

An interactive page for seeing how the JavaScript event loop orders your code.

- **Simulation tab:** step through a snippet and watch the call stack, the nextTick and microtask queues, timers, setImmediate and animation frames, with each phase of the loop lighting up. Switch between Node and browser rules.
- **Real engine tab:** runs the same code in your browser's own JavaScript engine and records every queued and executed callback with real timings, then compares the output with the simulation.

It's a single static file, `index.html`, with no build step. Open it in a browser or serve the folder with any static host.

## Run locally

```bash
open index.html
```

## Limits

The simulation models ordering rules for console.log, setTimeout, setImmediate, process.nextTick, queueMicrotask, promises, async/await, requestAnimationFrame, fetch and fs.readFile. It skips if, for and other control flow. The real engine tab runs in the browser, so Node-only APIs aren't available there.
