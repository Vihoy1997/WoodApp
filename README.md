# WoodLab Furniture Builder

A browser-based furniture design tool for assembling projects from 3D
primitives, choosing materials and stock profiles, and estimating the material
to purchase.

## Features

- Choose from a material-and-stock dropdown before adding a shape
- Switch all dimensions between metric centimetres and imperial inches
- Choose a board/box, panel/sheet, cylinder, or sphere and add it from the
  material/stock panel
- Use Place, Move, Rotate, and Join modes in the 3D view
- Manipulate selected pieces with visible 3D translation and rotation handles
- Join pieces with On top, Flush, Center, or Align edge relations
- Select and drag furniture parts in the 3D scene
- Snap dragged pieces to nearby piece centers and edges
- Align a selected piece to the nearest piece or place it on top of one
- Rotate pieces around X, Y, or Z and flip them
- Hold Shift and drag a piece to rotate it freely through 360°
- Hold Alt and drag a piece vertically to move it up or down
- Keep 3D zoom and side-panel scrolling in separate interaction zones
- Draw a board quickly with Ctrl-click, then Ctrl-click again to finish the line
- Duplicate with D, rotate with R, flip with Shift+R, nudge with arrow keys,
  and delete with Delete
- Edit dimensions, quantity, position, material, stock profile, and purchase basis
- Use built-in Plywood thicknesses, Pine 2x4 and 4x4 stock, Oak, and MDF examples
- Add custom materials and stock profiles
- Estimate purchase counts and material cost with simple sums
- Save projects in browser local storage
- Run without a build step

The current calculator uses simple totals. It does not yet optimize cuts or
sheet layouts; that is planned for a later version.

## Files

- `index.html` - the furniture builder
- `bookshelf.html` - the older bookshelf planner, retained for reference
- `wrangler.jsonc` - Cloudflare Workers static-assets configuration

## Run locally

Open `index.html` directly in a browser, or serve the repository root with a
static HTTP server:

```sh
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000/
```

The 3D view uses Three.js from a CDN, so an internet connection is required for
the 3D library. Project data is stored only in the current browser.

## Purchase calculation

The interface can display centimetres or inches. Stored dimensions use
centimetres internally. Each part can use one of three purchase bases:

- **Length** - adds the part length multiplied by its quantity
- **Area** - adds length × width × quantity
- **Volume** - adds length × width × height × quantity

The matching stock profile defines the capacity of one purchasable item. The
app divides the required total by that capacity and rounds up. For example,
four 100 cm boards from an 800 cm stock item require one stock item.

## Deploy with Cloudflare Workers

The `wrangler.jsonc` file configures the repository root as the static assets
directory. From the repository root:

```sh
npx wrangler deploy
```

For a local Cloudflare-compatible preview:

```sh
npx wrangler dev
```
