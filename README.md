# Away3D 4 (away3d-core-fp11)

**Away3D 4** (v4.1.6) is an open-source, GPU-accelerated real-time 3D graphics engine for ActionScript 3 and Stage3D, packaged for Adobe AIR via [apm (AIR Package Manager)](https://github.com/airsdk/apm).

This repository is a fork of [away3d/away3d-core-fp11](https://github.com/away3d/away3d-core-fp11) (tagged `v4.1.6`) adding `apm` build and release packaging.

## Installation

### Using `apm` (Recommended)

Install the precompiled **SWC** package:

```bash
apm install away3d
```

### Manual Installation

Download `away3d.swc` (or the `.airpackage`) from [GitHub Releases](https://github.com/distriqt/away3d-core-fp11/releases), or add the `src/` directory to your ActionScript source path (keeping the sibling `pb/` folder intact for embedded Pixel Bender kernels).

> **Requirement:** Targets Adobe AIR / Stage3D (`renderMode` set to `direct` in your AIR application descriptor).

## Quick Start

```actionscript
import away3d.containers.View3D;
import away3d.entities.Mesh;
import away3d.materials.ColorMaterial;
import away3d.primitives.CubeGeometry;

import flash.display.Sprite;
import flash.events.Event;

public class Main extends Sprite
{
    private var _view:View3D;
    private var _cube:Mesh;

    public function Main()
    {
        _view = new View3D();
        addChild(_view);

        _cube = new Mesh(new CubeGeometry(100, 100, 100), new ColorMaterial(0x3399ff));
        _view.scene.addChild(_cube);

        addEventListener(Event.ENTER_FRAME, onEnterFrame);
    }

    private function onEnterFrame(event:Event):void
    {
        _cube.rotationY += 1;
        _view.render();
    }
}
```

## Building from Source

Requires [Apache Ant](https://ant.apache.org/), an [Adobe AIR SDK](https://airsdk.harman.com/) (`AIR_HOME` environment variable), and [apm](https://github.com/airsdk/apm).

```bash
# One-time setup on a clean Ant install (downloads ant-contrib)
ant bootstrap

# Compile dist/away3d.swc
ant swc

# Build the SWC AIR package into dist/
ant

# Remove generated build outputs
ant clean
```

## Credits

- **Away3D:** The Away Foundation & The Away3D Team ([away3d/away3d-core-fp11](https://github.com/away3d/away3d-core-fp11))

## License

Away3D is distributed under the **Apache License, Version 2.0**. See [away3d-license.txt](away3d-license.txt) for full details.
