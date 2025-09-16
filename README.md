# 3D Tiles Renderer with Google Maps Aerial View

This project renders 3D tiles from Cesium Ion's Google Maps Photorealistic 3D Tiles dataset using Three.js and the 3d-tiles-renderer library.

## Features

- Renders Google Maps Photorealistic 3D Tiles
- Orbit controls for navigation
- Polygon-based clipping/boundary system
- Brightness enhancement for better visibility
- Configurable camera constraints
- Multi-layer rendering support

## Prerequisites

- Node.js and npm
- A Cesium Ion account and access token
- Access to Google Maps Photorealistic 3D Tiles (Asset ID: 2275207)

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

1. Start the development server:
   ```bash
   npm run dev
   ```

2. Open your browser and navigate to:
   ```
   http://localhost:5173/?cesiumToken=YOUR_CESIUM_ION_TOKEN
   ```
   
   Replace `YOUR_CESIUM_ION_TOKEN` with your actual Cesium Ion access token.

## Configuration

### Location
The default location is set to coordinates:
- Latitude: 7.6455°
- Longitude: 122.4°

You can modify these in `googleMapsAerial.js`:
```javascript
const lat = 7.6455
const lon = 122.4
```

### Camera Settings
- Near clip: 200 units
- Far clip: 2,600,000 units
- Min distance: 500 units
- Max distance: 2,000,000 units

### Boundary Clipping
The project includes a polygon-based clipping system that restricts rendering to a defined area. The boundary is currently set as a 10-point convex polygon with a radius of approximately 600 units.

## Technical Details

### Rendering Pipeline
1. **Tiles Layer (Layer 0)**: 3D tiles with custom clipping shader
2. **Boundary Layer (Layer 1)**: Semi-transparent boundary walls (currently disabled)

### Shader System
- Custom vertex/fragment shaders for polygon-based clipping
- Brightness enhancement (3.5x multiplier)
- Texture and color support

### Plugins Used
- `CesiumIonAuthPlugin`: Authentication with Cesium Ion
- `TileCompressionPlugin`: Handles compressed tile formats
- `TilesFadePlugin`: Smooth tile transitions
- `GLTFExtensionsPlugin`: DRACO compression support
- `ReorientationPlugin`: Proper geographic orientation

## Obtaining a Cesium Ion Token

1. Sign up for a free account at [Cesium Ion](https://cesium.com/ion/)
2. Create a new token in your account dashboard
3. Ensure the token has access to asset ID 2275207 (Google Maps Photorealistic 3D Tiles)

## Troubleshooting

- **"Cesium Ion Token Required" error**: Make sure you've added the `cesiumToken` parameter to your URL
- **Tiles not loading**: Verify your token has access to the Google Maps 3D Tiles asset
- **Performance issues**: Try adjusting the camera min/max distance constraints

## License

This project uses the 3d-tiles-renderer library and requires appropriate licenses for Cesium Ion and Google Maps data usage.
