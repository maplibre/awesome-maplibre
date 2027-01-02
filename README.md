[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

# Awesome MapLibre

A collection of awesome things that use or support [MapLibre](https://maplibre.org)!

MapLibre [Core projects](https://github.com/maplibre/maplibre/blob/main/PROJECT_TIERS.md)
are designated with a ✅, and hosted projects with a 💙.

## Map Rendering

- ✅ [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) - A map SDK for rendering maps on the Web.
- ✅ [MapLibre Native](https://github.com/maplibre/maplibre-native) - A maps SDK for rendering maps on devices, in apps, and on the server.
- ✅ [MapLibre Plugins for Android](https://github.com/maplibre/maplibre-plugins-android) - A collection of plugins for MapLibre on Android; the annotation plugin is a core project.
- ✅ [MapLibre Gestures for Android](https://github.com/maplibre/maplibre-gestures-android) - Detects and handles user gestures on an Android device; used by MapLibre Native for Android.
- 💙 [MapLibre RS](https://github.com/maplibre/maplibre-rs) - Experimental map rendering library written in Rust.
- 💙 [Navara](https://github.com/maplibre/navara) - Extensible 3D map engine for a wide range of GIS data, from satellite imagery and terrain to 3D models.
- 💙 [mln-rs](https://github.com/maplibre/mln-rs) - A Rust port of MapLibre Native.
- [Ortho Earth](https://github.com/kenjiyoshidahome2026-bit/ortho-earth) - Renders MapLibre styles on an always-spherical WebGPU/WebGL2 globe, with an Equal Earth flat map.
- [blood-map](https://github.com/chungjung-d/blood-map) - Renders MapLibre styles in web pages, desktop windows, apps and image files, with or without a GPU. Written in Blood. [demo](https://chungjung-d.github.io/blood-map/)

## Map Styling

- ✅ [MapLibre style specification](https://github.com/maplibre/maplibre-style-spec) - The MapLibre Style Specification, a JSON-based format for styling maps.
- ✅ [MapLibre Tile specification](https://github.com/maplibre/maplibre-tile-spec) - MapLibre Tile (MLT), a next-generation vector tile format.
- [Expressive](https://github.com/falseinput/expressive) - A DSL that compiles to MapLibre style JSON, with variables, color functions, zoom curves and imports. [demo](https://falseinput.github.io/expressive/)
- [maplibre-expr](https://github.com/builtbyfield/maplibre-expr) - Type-safe MapLibre style expressions for TypeScript, so a broken expression shows up in your editor or your tests, not as a missing layer on the map. [demo](https://builtbyfield.github.io/maplibre-expr/)
- [Obsidian Map Style](https://github.com/creative-context/obsidian-map-style) - A dark basemap style for MapLibre GL JS on Protomaps tiles, designed to sit behind data. [demo](https://creative-context.github.io/obsidian-map-style/)

### Style Editors

- 💙 [Maputnik](https://github.com/maplibre/maputnik) - A visual style editor for MapLibre GL JS. Hosted at [maplibre.org/maputnik](https://maplibre.org/maputnik)
- [MapLibre VSCode Extension](https://github.com/Kanahiro/maplibre-vscode-extension) - VSCode Extension for viewing/editing MapLibre Style.
- [MapPoster](https://mapposter.xyz/) - A custom city map editor that uses MapLibre GL JS for artistic themes.
- [Maputnik inline](https://github.com/marucjmar/maputnik-inline-plugin) - Inline [Maputnik](https://github.com/maplibre/maputnik) style editor control.
- [Theme](https://github.com/lhapaipai/maplibre-theme) - Custom themes for your MapLibre GL Js Web app. [demo](https://maplibre-theme.pentatrion.com/)

### Font Glyph Generation

- 💙 [Font Maker](https://github.com/maplibre/font-maker) - web app to convert font files into SDF fontstacks for use in MapLibre.
- [SDF Font Tools](https://github.com/stadiamaps/sdf_font_tools) - A CLI tool for generating SDF fontstacks from fonts (similar to FontMaker), as well as crates which let you build fontstacks on the fly (used in MapLibre Martin).

### Sprite Generation

- [Figmasset](https://github.com/stamen/figmasset) - Figmasset is a tool to facilitate bulk-loading assets from Figma into a JavaScript application.
- [Spreet](https://github.com/flother/spreet) - Spreet is a command-line tool that creates a spritesheet (aka texture atlas) from a directory of SVG images.
- [Sprite One](https://www.npmjs.com/package/@unvt/sprite-one) - Generate sprite image and json without Mapnik.

## Navigation & Directions

- 💙 [MapLibre Navigation SDK for iOS](https://github.com/maplibre/maplibre-navigation-ios) - Turn-by-turn navigation built on MapLibre; a FOSS fork of Mapbox Navigation
- 💙 [MapLibre Navigation SDK for Android](https://github.com/maplibre/maplibre-navigation-android) - Turn-by-turn navigation built on MapLibre; a FOSS fork of Mapbox Navigation
- 💙 [MapLibre GL Directions](https://github.com/maplibre/maplibre-gl-directions) - A plugin to show routing directions on a MapLibre GL JS map
- [any-routing](https://marucjmar.github.io/any-routing/) - A modular plugin for calculating routes.
- [Ferrostar](https://github.com/stadiamaps/ferrostar) - A turn-by-turn navigation SDK built from the ground up using MapLibre on iOS, Android, and the web.
- [OMT Router](https://abelvm.github.io/omt-router/) - Fast, accurate client-side routing engine for OpenMapTiles

## Bindings

### Flutter

- 💙 [flutter-maplibre-gl](https://github.com/maplibre/flutter-maplibre-gl) - Bindings for Flutter on Android, iOS and Web, on pub.dev at [pub.dev/packages/maplibre_gl](https://pub.dev/packages/maplibre_gl)
- 💙 [flutter-maplibre](https://github.com/maplibre/flutter-maplibre) - A fresh, modern take on Flutter bindings for MapLibre Native.

### React Native

- 💙 [MapLibre React Native](https://github.com/maplibre/maplibre-react-native) - A MapLibre module for React Native (including Expo sup).

### SwiftUI

- 💙 [MapLibre SwiftUI DSL](https://github.com/maplibre/swiftui-dsl) - A Swift package bridging the gap between MapLibre Native and SwiftUI with MapKit-like ease of use.

### Jetpack Compose or Compose Multiplatform

- 💙 [MapLibre Compose](https://github.com/maplibre/maplibre-compose) - a Compose Multiplatform library to add interactive vector tile maps to your Android and iOS app.
- [MapLibre Compose Playground](https://github.com/Rallista/maplibre-compose-playground) - A Jetpack Compose library that takes inspiration from Ramani, but leans towards API similarity with the SwiftUI DSL and de-emphasizes drawing/editing.
- [Ramani Maps](https://github.com/ramani-maps/ramani-maps) - A Jetpack Compose library to manipulate maps on Android.
- [SKAMIR Maps](https://github.com/skamirmaps/skamirmaps) - Kotlin Multiplatform wrapper for MapLibre Native

### Python

- [leafmap](https://github.com/opengeos/leafmap/) - A python package that sups the MapLibre mapping backend with docs [leafmap.org](https://leafmap.org) and examples [leafmap.org/maplibre/overview](https://leafmap.org/maplibre/overview)
- [plotly.py](https://plotly.com/python/maps/) - Create analytical geospatial figures with MapLibre GL JS in python.
- [py-maplibregl](https://github.com/eoda-dev/py-maplibregl) - Python bindings for MapLibre GL JS with docs [eoda-dev.github.io/py-maplibregl](https://eoda-dev.github.io/py-maplibregl/) and examples [eoda-dev.github.io/py-maplibregl/examples/road_safety](https://eoda-dev.github.io/py-maplibregl/examples/road_safety/).

### Qt (C++)

- 💙 [maplibre-native-qt](https://github.com/maplibre/maplibre-native-qt) - MapLibre Native Qt bindings and Qt Location MapLibre Plugin

### R

- [mapgl](https://github.com/walkerke/mapgl) - R bindings for MapLibre GL JS with docs at [walker-data.com/mapgl](https://walker-data.com/mapgl)

### Rust

- 💙 [maplibre-native-rs](https://github.com/maplibre/maplibre-native-rs) - Rust bindings for MapLibre Native
- 💙 [maplibre-native-slint](https://github.com/maplibre/maplibre-native-slint) - MapLibre Native integration for the Slint UI toolkit.

### C

- 💙 [maplibre-native-ffi](https://github.com/maplibre/maplibre-native-ffi) - Experimental C API for MapLibre Native, for low-level language bindings and host integrations.

### JavaScript

<!-- [JAVASCRIPT-BINDINGS]:BEGIN -->

#### [Angular](https://angular.dev/)

- 💙 [ngx-maplibre-gl](https://github.com/maplibre/ngx-maplibre-gl) - Angular binding with hosted demos at [maplibre.org/ngx-maplibre-gl/demo](https://maplibre.org/ngx-maplibre-gl/demo/)

#### [Astro](https://astro.build)

- [maps-withastro](https://github.com/roblabs/maps-withastro) - Bring Leaflet & MapLibre maps directly into Astro.

#### [Echarts](https://echarts.apache.org/en/index.html)

- [@naivemap/maplibre-gl-echarts-layer](https://www.naivemap.com/map-gl-layers/api/maplibre-gl-echarts-layer/) - Integrate Apache ECharts' Lines and Scatter charts.
- [echartslayer](https://github.com/lzxue/echartLayer) - Provides an echarts integration.

#### [Elm](https://elm-lang.org)

- [elm-mapbox](https://package.elm-lang.org/packages/gampleman/elm-mapbox/latest/) - Provides an Elm integration.

#### [Ember](https://emberjs.com)

- [ember-mapbox-gl](https://github.com/kturney/ember-mapbox-gl) - Provides an Ember integration.

#### [Jekyll](https://jekyllrb.com/)

- [jekyll-maplibre](https://github.com/rriemann/jekyll-maplibre) - Provides a Jekyll integration (plug-in).

#### [React](https://react.dev/)

- [Lodge Maps](https://github.com/lodge-data/maps) - React components for MapLibre GL JS and deck.gl with timed routes, area selection and a [Boston rail replay](https://lodgeplatform.com/a/exapp_1f69276a9ab4911ddf00c1a19a0796af49f49b4110ada857).
- [maplibre-react-components](https://maplibre-react-components.pentatrion.com/) - Lightweight MapLibre only binding for React.
- [react-map-components-maplibre](https://github.com/mapcomponents/react-map-components-maplibre) - A React component framework for declarative GIS application development with demos in their [showcase](https://catalogue.mapcomponents.org/) and [docs](https://mapcomponents.github.io/react-map-components-maplibre)
- [react-map-gl](https://visgl.github.io/react-map-gl/docs/get-started#using-with-a-compatible-fork) - A suite of React components for mapbox-gl, maplibre-gl or compatible libraries
- [react-mapbox-gl](https://github.com/alex3165/react-mapbox-gl) - Provides a React integration.

#### [Solid](https://www.solidjs.com/)

- [maplibre-solidjs](https://github.com/BenjaminLucier/maplibre-solidjs) - SolidJS 2 components for MapLibre GL JS, with [docs and examples](https://benjaminlucier.github.io/maplibre-solidjs/).

#### [Svelte](https://svelte.dev)

- [svelte-maplibre](https://github.com/dimfeld/svelte-maplibre) - Provides a Svelte integration.
- [svelte-maplibre-components](https://github.com/watergis/svelte-maplibre-components) - A set of maplibre plugins to integrate with svelte/sveltekit. The repository consists of various useful plugins such as ex plugin, legend plugin, measure plugin, attribute table plugin, tour plugin, etc.
- [svelte-maplibre-gl](https://github.com/MIERUNE/svelte-maplibre-gl) - Svelte (v5) component wrapping MapLibre GL JS to provide declarative handling of GL JS through familiar API.
- [sveltekit-maplibre-boilerplate](https://github.com/watergis/sveltekit-maplibre-boilerplate) - A preconfigured template repository develop a MapLibre application in svelte/sveltekit.

#### [VueJS](https://vuejs.org/)

- [@indoorequal/vue-maplibre-gl](https://github.com/indoorequal/vue-maplibre-gl) - Vue 3 plugin for maplibre-gl-js
- [LibreGL](https://github.com/themustafaomar/libregl) - A powerful Vue library for Maplibre with an intuitive API, and a collection of highly customizable components.

#### [Webtoolkit](https://www.webtoolkit.eu/wt)

- [wtMapbox](https://github.com/yvanvds/wtMapbox) - Provides a Webtoolkit integration.

#### Vanilla JS

- [plotly.js](https://plotly.com/javascript/maps/) - Create analytical geospatial figures with MapLibre GL JS in javascript.

<!-- [JAVASCRIPT-BINDINGS]:END -->

<!-- [JAVASCRIPT-PLUGINS]:BEGIN -->

## User Interface Plugins

- 💙 [maplibre-gl-compare](https://github.com/maplibre/maplibre-gl-compare) - Enables users to compare two maps by swiping left and right.
- [Gauge Legend](https://github.com/AbelVM/gauge_legend) - Dynamic gauge legend for MapLibre GL JS
- [location-picker](https://github.com/cyphercodes/location-picker) - A form field for picking one point: the user pans the map under a fixed pin and the form submits its latitude/longitude. Web component and class with a MapLibre GL JS provider (bring your own `maplibre-gl`). [docs](https://github.com/cyphercodes/location-picker/blob/master/docs/providers.md#maplibre)
- [map-gl-style-switcher](https://github.com/muimsd/map-gl-style-switcher) - A customizable style switcher control for MapLibre GL JS, also has a `react-map-gl` wrapper.
- [mapbox-gl-controls](https://github.com/bravecow/mapbox-gl-controls) - Adds controls for a ruler, style inspector, localization, and style switcher.
- [mapbox-gl-draw](https://github.com/mapbox/mapbox-gl-draw) - Adds support for drawing and editing features on maps.
- [mapbox-gl-infobox](https://github.com/el/infobox-control) - Adds a control to display an infobox or a gradient.
- [mapbox-gl-valhalla](https://github.com/watergis/mapbox-gl-valhalla) - Adds a control to provide isochrone features from valhalla server.
- [maplibre-compass-pro](https://github.com/jedluk/maplibre-compass-pro) - old fashioned compass (with compass rose) for Maplibre GL. [demo](https://codesandbox.io/p/sandbox/peaceful-mirzakhani-tv38ck)
- [maplibre-geoman](https://github.com/geoman-io/maplibre-geoman) - Plugin for drawing and editing geometry layers. [demo](https://geoman.io/demo/maplibre)
- [maplibre-gl-basemaps](https://github.com/ka7eh/maplibre-gl-basemaps) - A plugin for switching between raster basemaps.
- [maplibre-gl-calm-spot](https://github.com/alexadams6ix/maplibre-gl-calm-spot) - Finds a calm place on the map for a title or a place name, in a colour that can be read there (WCAG 2.2). [demo](https://alexadams6ix.github.io/maplibre-gl-calm-spot/demo/); made by the [imagera.ai Team](https://imagera.ai/).
- [maplibre-gl-climbs](https://github.com/bikingnetwork/maplibre-gl-climbs) - Finds the climbs in a GPX track, colours them by gradient and shows the profile of each one, also on 3D terrain. [demo](https://bikingnetwork.github.io/maplibre-gl-climbs/)
- [maplibre-gl-elevation](https://github.com/watergis/maplibre-gl-elevation) - Adds a control to retrieve altitude from terrain RGB tilesets.
- [maplibre-gl-export](https://github.com/watergis/maplibre-gl-export) - Adds a control that exports the map as a PDF or images such as PNG, JPEG and SVG.
- [maplibre-gl-floorplan](https://github.com/TaroSchenker/maplibre-gl-floorplan) - Renders multi-level RFC-7946 indoor GeoJSON floor plans (rooms, wall strokes, optional 3D wall extrusions, and labels) with a level-switcher control; maintained by [Floor Plan Drawer](https://floorplandrawer.com/).
- [maplibre-gl-footprint](https://github.com/akarievents/maplibre-gl-footprint) - Puts rectangles with a real size in metres (a stage, a tent, a truck) on the map, to move and turn by mouse, touch or keyboard. [demo](https://akarievents.github.io/maplibre-gl-footprint/); made by [Akari Events](https://www.akari-events.de/en/).
- [maplibre-gl-layers-control](https://github.com/mvt-proj/maplibre-gl-layers-control) - It allows to show/hide layers, opacity control and integration with legends.
- [maplibre-gl-legend](https://github.com/watergis/maplibre-gl-legend) - Adds a control that shows a legend generated from the map style.
- [maplibre-gl-map-to-image](https://github.com/Willjfield/maplibre-gl-map-to-image) - Creates static image data from a map and sets it as the src of a target html image element. Similar to maplibre-gl-export but intended for use cases where you are embedding the image in a document rather than printing full page.
- [maplibre-gl-measures](https://github.com/jdsantos/maplibre-gl-measures) - A plugin for taking measures on the map.
- [maplibre-gl-multiple-color-draw](https://github.com/kashishgadhiya/maplibre-gl-multiple-color-draw) - Draw lines, polygons, and freehand shapes with individual colors per feature. Includes React hook, TypeScript support, and GeoJSON export. [npm](https://www.npmjs.com/package/maplibre-gl-multiple-color-draw) · [demo](https://maplibre-gl-multiple-color-draw-dem.vercel.app/)
- [maplibre-gl-opacity](https://github.com/mug-jp/maplibre-gl-opacity) - A plugin to switch layer like Leaflet.control.layers, and update opacities. [demo](https://mug-jp.github.io/maplibre-gl-opacity/)
- [maplibre-gl-panoramax](https://github.com/clement-igonet/maplibre-gl-panoramax) - Browse and fix [Panoramax](https://panoramax.fr) street-level imagery on any MapLibre map: federated catalog client, coverage layers with filters, sequence navigation, and orientation corrections written back to the source instance via the official API. [demo](https://clement-igonet.github.io/maplibre-gl-panoramax/docs/npm-check.html)
- [maplibre-gl-photosphere](https://github.com/clement-igonet/maplibre-gl-photosphere) - A plugin to enter an immersive 360° photosphere anchored at a geographic point, look around (mouse, touch or keyboard), and exit back to the map. Supports Street-View-style navigation between panoramas. [demo](https://clement-igonet.github.io/maplibre-gl-photosphere/)
- [maplibre-gl-style-flipper](https://github.com/geoglify/maplibre-gl-style-flipper) - A custom control to switch between different map styles in MapLibre GL JS.
- [maplibre-gl-temporal-control](https://github.com/mug-jp/maplibre-gl-temporal-control) - A plugin to easily animate temporal data. [demo](https://mug-jp.github.io/maplibre-gl-temporal-control/raster.html)
- [maplibre-label-callout](https://github.com/leoneljdias/maplibre-label-callout) - Labels with connector lines for MapLibre GL JS. [demo](https://leoneljdias.github.io/maplibre-label-callout/demo/) · [npm](https://www.npmjs.com/package/@leoneljdias/maplibre-label-callout)
- [maplibre-pegman](https://github.com/rezw4n/maplibre-pegman) - Plugin that integrates Google Street View into any MapLibre map.
- [maplibre-preload](https://github.com/AbelVM/maplibre-preload) - A tiny zero-configuration plugin for preloading tiles and smoothen the experience when using targeted movements in MapLibre GL JS.
- [maplibre-transition](https://github.com/popkinj/maplibre-transition) - A plugin for smooth transitions between map styles. [demo](https://popkinj.github.io/maplibre-transition/)
- [maplibre-ui-translations](https://github.com/spwoodcock/maplibre-ui-translations) - Community translations for the default MapLibre UI.
- [maplibre-whatsapp-location](https://github.com/arabybot/maplibre-whatsapp-location) - A control that lets a visitor put a pin on their door and send the place to a WhatsApp number, plus a function that writes the map's labels in Arabic. [docs](https://arabybot.com/integrations/maplibre?lang=en)
- [maplibregl-minimap](https://github.com/JabSYsEmb/maplibregl-minimap) - Customizable minimap Control for maplibregl.
- [route-snapper](https://github.com/dabreegster/route_snapper) - Draw routes and areas snapped to roads.
- [Terra Draw](https://www.github.com/JamesLMilner/terra-draw) - The library has a MapLibre GL JS adapter to provide drawing and geometry editing functionality to the map

## Geocoding & Search Plugins

- 💙 [maplibre-gl-geocoder](https://github.com/maplibre/maplibre-gl-geocoder) - Adds a geocoder control.
- [@mailwoman/maplibre-geocoder](https://github.com/sister-software/mailwoman/tree/main/packages/maplibre-geocoder) - Zero-React geocoder control and typed HTTP adapter for Mailwoman, Photon, Nominatim, and custom offline providers. [npm](https://www.npmjs.com/package/@mailwoman/maplibre-geocoder)
- [mapbox.photon](https://github.com/watergis/mapbox.photon) - Adds a control to provide a geocoding feature from Photon API.
- [maplibre-search-box](https://github.com/stadiamaps/maplibre-search-box) - Adds a control for searching for places using Stadia Maps.
- [mapricot-maplibre-geocoder](https://github.com/mapricothq/mapricot-maplibre-geocoder) - Adds address search, autocomplete, and reverse geocoding using the Mapricot API.
- [maptiler-geocoding-control](https://github.com/maptiler/maptiler-geocoding-control) - Adds a geocoding control for searching for places using MapTiler API. [docs](https://docs.maptiler.com/sdk-js/modules/geocoding/)
- [opengeocoding-maplibre](https://github.com/Mokto/opengeocoding-maplibre) - Adds address search and free autocomplete from OpenGeocoding to maplibre-gl-geocoder.

## Map Rendering Plugins

- 💙 [MapLibre GL Leaflet](https://github.com/maplibre/maplibre-gl-leaflet) - A plugin for rendering MapLibre styles in [Leaflet](https://leafletjs.com).
- [Americana Shield Renderer](https://www.npmjs.com/package/@americana/maplibre-shield-generator) – Renders route markers for highway systems around the world.
- [backproj/maplibre-proj](https://github.com/willcohen/backproj) - Display MapLibre maps in any CRS supported by [PROJ](https://proj.org/), using [proj-wasm](https://github.com/willcohen/clj-proj) (PROJ transpiled to WebAssembly). [demo](https://willcohen.github.io/backproj/)
- [deck.gl](https://github.com/visgl/deck.gl) - Adds advanced WebGL visualization layers.
- [Diplomat](https://github.com/osm-americana/diplomat/) – Automatically localizes the map into the user’s language.
- [flowmap.blue](https://github.com/ilyabo/flowmap.blue) - Render a geographic flow map visualization from a spreadsheet published on Google Sheets.
- [geogrid-maplibre-gl](https://github.com/falseinput/geogrid-maplibre-gl) - Renders customizable graticule (geographic grid).
- [H3J / H3T](https://github.com/INSPIDE/h3j-h3t) - Light [H3](https://h3geo.org/) data formats for client side geometry generation and rendering using MapLibre GL JS
- [L7-maplibre-gl](https://github.com/antvis/l7) - Adds large-scale WebGL-powered geospatial data visualization framework to maplibre-gl.[demo](https://l7.antv.antgroup.com/examples/map/map/#maplibre)
- [mapbox-gl-language](https://github.com/mapbox/mapbox-gl-language/) - Automatically localizes the map into the user’s language.
- [mapbox-gl-rtl-text](https://github.com/mapbox/mapbox-gl-rtl-text) - Adds right-to-left text support.
- [mapbox-gl-traffic](https://github.com/mapbox/mapbox-gl-traffic) - Hide and show traffic layers on your map with an optional toggle button.
- [maplibre-adiff-viewer](https://github.com/OSMCha/maplibre-adiff-viewer/) – Visualizes OpenStreetMap augmented diffs.
- [maplibre-contour](https://github.com/onthegomap/maplibre-contour) - Renders contour lines from raster DEM tiles in MapLibre GL JS.
- [maplibre-contourmap](https://github.com/AbelVM/maplibre-contourmap) - Renders contour lines from vector sources in MapLibre GL JS. [demo](https://abelvm.github.io/maplibre-contourmap/example/)
- [maplibre-gl-complex-text](https://github.com/wipfli/maplibre-gl-complex-text) - Adds support for some complex scripts including Khmer and Devanagari.
- [maplibre-gl-dates](https://github.com/OpenHistoricalMap/maplibre-gl-dates/) – Filters a time-enabled map by date. Optimized for OpenHistoricalMap vector tiles.
- [maplibre-gl-lanes](https://github.com/c0nsumer/maplibre-gl-lanes) - Draws routes that share paths as ordered parallel lanes, the transit-map look, with crossing minimization, smooth junctions, and constant pixel spacing at every zoom. [demo](https://c0nsumer.github.io/maplibre-gl-lanes/)
- [maplibre-gl-mask-plugin](https://codeberg.org/mguihal/maplibre-gl-mask-plugin) - Renders a mask around a geojson feature in MapLibre GL JS. [demo](https://mguihal.codeberg.page/maplibre-gl-mask-plugin)
- [maplibre-gl-shading](https://github.com/FreemapSlovakia/maplibre-gl-shading) - Combines any number of terrain shadings (hillshades, slope, aspect, curvature, sky view, contours and more) from raster DEM tiles in one layer. [demo](https://freemapslovakia.github.io/maplibre-gl-shading/)
- [maplibre-gl-teritorio-cluster](https://github.com/teritorio/maplibre-gl-teritorio-cluster) - Clustering plugin implementing a MapLibre GL Layer with configurable HTML clustering renderer and support of events.
- [maplibre-gl-vector-text-protocol](https://github.com/jimmyrocks/maplibre-gl-vector-text-protocol) - Supports `CSV`, `TSV`, `Topojson`, `KML`, `GPX`, and `TCX` formats using the addProtocol feature.
- [maplibre-glass-css](https://github.com/corb555/maplibre-glass-css) - A glass UI theme for standard MapLibre controls.
- [maplibre-gleo](https://gitlab.com/IvanSanchez/maplibre-gleo) - Adds symbols using the "gleo" WebGL map rendering library.
- [maplibre-image-plugins](https://github.com/lucaswoj/maplibre-image-plugins) - Animated icons from GIF, animated WebP, APNG, or AVIF files, plus a pulsing location dot, rendered on the GPU via `StyleImageWebGLData`. [demo](https://lucaswoj.github.io/maplibre-image-plugins/)
- [maplibre-merge-protocol](https://github.com/indus/maplibre-merge-protocol) - A custom protocol for merging geometry with attributes from multiple tilesets in MapLibre. [demo](https://maplibre-merge-protocol.js.org/)
- [maplibre-three-plugin](https://github.com/dvt3d/maplibre-three-plugin) - A bridge plugin that cleverly connects MapLibre GL JS with Three.js, enabling developers to implement 3D rendering and animation on maps.

## Layer Types Plugins

- [@naivemap/maplibre-gl-image-layer](https://www.naivemap.com/map-gl-layers/api/maplibre-gl-image-layer/) - A versatile layer for displaying georeferenced images with various projections (using proj4js) on the map.
- [Allmaps Maplibre](https://github.com/allmaps/allmaps/tree/main/packages/maplibre) - A package for displaying georeferenced [IIIF](https://iiif.io/) images by loading [Georeference Annotations](https://preview.iiif.io/api/georef/extension/georef/) and using WebGL to transform and overlay the images on their correct geographical position.
- [esri-gl](https://github.com/muimsd/esri-gl) - A module for making it easier to use Esri services in MapLibre GL JS, alternative to esri-leaflet for WebGL.
- [mapbox-exif-layer](https://github.com/zwang-geog/mapbox-exif-layer) - Custom layers for wind particles from JPEG or GeoTIFF, smooth non-blocky weather display, and small whole-file GeoTIFF preview; MapLibre globe supported. [demo](https://www.mapbox-exif-layer.com/maplibre-gl-js-globe-projection-demo/index.html)
- [mapbox-gl-arcgis-featureserver](https://github.com/rowanwins/mapbox-gl-arcgis-featureserver) - A library for retrieving features from an ArcGIS FeatureServer or MapServer. This library makes tiled requests rather than simply requesting every feature.
- [mapbox-gl-esri-sources](https://github.com/frontiersi/mapbox-gl-esri-sources) - A library for making it easier to use Esri services in MapLibre GL JS. Supports Esri Map Services (dynamic & tiled), Esri Vector Tile Services & Esri Vector Basemap Styles.
- [mapbox-gl-flatgeobuf](https://github.com/rowanwins/mapbox-gl-flatgeobuf) - A library for retrieving features from FlatGeobuf file using a tiled approach. Compatible with MapLibre GL JS and Mapbox GL JS.
- [mapbox-gl-ogc-feature-collection](https://github.com/mkeller3/mapbox-gl-ogc-feature-collection) - A small package for requesting geojson from an OGC Feature API endpoint to serve tiles in MapBox/MapLibre.
- [maplibre-cog-protocol](https://github.com/geomatico/maplibre-cog-protocol) - Custom protocol to load Cloud Optimized GeoTIFFs (COG) in Maplibre GL JS.
- [maplibre-gl-dot-density](https://github.com/zwang-geog/maplibre-gl-dot-density) - Custom dot density layer painting 1-pixel dots inside polygon vector tiles (PMTiles or XYZ), so populated places look lit and sparsely populated places look dim. [demo](https://zwang-geog.github.io/maplibre-gl-dot-density/)
- [maplibre-gl-esri](https://github.com/ignaciofagian/maplibre-gl-esri) - Plugins for ArcGIS services: converts a layer's renderers, Esri and CIM symbols, labels and legend into MapLibre style layers, displays MapServer dynamic layers with identify, and loads FeatureServer and MapServer features by tiles as quantized PBF. [demo](https://ignaciofagian.github.io/maplibre-gl-esri/)
- [maplibre-gl-lidar](https://github.com/opengeos/maplibre-gl-lidar) - A MapLibre GL JS plugin for rendering LIDAR point cloud data.
- [maplibre-gl-pie-charts](https://github.com/zwang-geog/maplibre-gl-pie-charts) - Custom layer drawing one pie or donut chart per feature from 2 to 8 numeric attributes, for comparing share patterns across geographic units. [demo](https://zwang-geog.github.io/maplibre-gl-pie-charts/demos/us-education/)
- [maplibre-google-maps](https://github.com/traccar/maplibre-google-maps) - A library for integrating Google Maps as raster layers into MapLibre GL JS. It uses the new Google Map Tiles API.
- [maplibre-landmarks](https://github.com/am2222/maplibre-landmarks) - 3D [Open Landmarks](https://open-landmarks.benmaps.fr) models, real roof shapes, trees, volumetric fog and clouds, rain, snow, animated water and power lines, rendered with [three.js](https://threejs.org) as custom layers. [demo](https://am2222.github.io/maplibre-landmarks/demo/)
- [ol-maplibre-layer](https://github.com/geoblocks/ol-maplibre-layer) - Render a MapLibre GL JS map as an [OpenLayers](https://openlayers.org/) layer.
- [PMTiles for MapLibre](https://github.com/protomaps/PMTiles/tree/main/js) - A library that uses addProtocol to read PMTIles. a single-file format for hosting tilesets without a server or API, just S3 or other storage providers.
- [s57-parser](https://github.com/devladpopov/s57-parser/tree/master/packages/maplibre) - Parses S-57 and S-101 nautical charts (ENC `.000` files) in the browser and adds them to the map as GeoJSON layers or as an S-52 styled canvas layer. [demo](https://devladpopov.github.io/s57-parser/maplibre.html)
- [veritiles](https://github.com/guillaumemichel/veritiles) - Verified [PMTiles](https://github.com/protomaps/PMTiles) from untrusted static hosting [demo](https://guillaumemichel.github.io/ipfs-pmtiles-demo/)

## Utility Libraries

- [@honua/sdk-js](https://github.com/honua-io/honua-sdk-js) - Typed multi-protocol data client for MapLibre: query ArcGIS/Esri GeoServices, OGC API, WFS, WMS, OData, and GeoParquet services and mount results as MapLibre sources, plus an ArcGIS-to-MapLibre migration codemod. [demo](https://honua-io.github.io/honua-sdk-js/guides/quickstart.html)
- [expression-jamsession](https://github.com/mapbox/expression-jamsession/) - Converts [Mapbox Studio formulas](https://www.mapbox.com/help/studio-manual-styles/#use-a-formula) into [expressions](https://maplibre.org/maplibre-style-spec/expressions/).
- [geojson-map-fit-mercator](https://github.com/tjdavey/geojson-map-fit-mercator) - Finds the optimal bearing, zoom and center point for fitting a set of GeoJSON features in a Mapbox GL or MapLibre GL viewport. [demo](https://tjdavey.github.io/geojson-map-fit-mercator/#preview)
- [map-gl-offline](https://github.com/muimsd/map-gl-offline) - A TypeScript-compatible npm package for MapLibre GL JS that enables comprehensive offline storage and usage of vector/raster tiles.
- [map-track-pos](https://github.com/utilmind/map-track-pos) - Saves and restores the last map view using localStorage, the URL hash, or both. Share a center and zoom level or geographic bounds that adapt to the viewer's screen. [demo](https://map-track-pos.utilmind.com/?engine=maplibre)
- [mapbox-choropleth](https://github.com/stevage/mapbox-choropleth) - Create a choropleth layer from a CSV source and a geometry source.
- [mapbox-expr-lang](https://github.com/amine-a11/mapbox-expr-lang) - A small language that compiles readable code into Mapbox/MapLibre expressions. [playground](https://amine-a11.github.io/mapbox-expr-lang/playground)
- [mapbox-gl-layer-groups](https://github.com/mapbox/mapbox-gl-layer-groups) - Manages layer groups.
- [mapbox-gl-sync-move](https://github.com/mapbox/mapbox-gl-sync-move) - Syncs movement between multiple maps.
- [mapbox-gl-utils](https://github.com/stevage/map-gl-utils) - Manage layers, sources, and properties with syntactic sugar and convenience functions.
- [Maperture](https://github.com/stamen/maperture) - A web application for comparing webmap styles.
- [maplibre-gl-video-export](https://github.com/bjperson/maplibre-gl-video-export) - Export map animations to videos (WebM VP9, MP4 H.264) with preset animations, waypoints, and geographic constraints.
- [maplibre-legend](https://github.com/mvt-proj/maplibre-legend) - Legends generator from a style.json developed in Rust. [crate](https://crates.io/crates/maplibre-legend)
- [maplibregl-mapbox-request-transformer](https://github.com/rowanwins/maplibregl-mapbox-request-transformer) - This library provides a request transforming function enabling the consumption of MapboxGL Styles in MapLibreGL.
- [maplibregl-theme](https://github.com/lhapaipai/maplibre-theme) - Custom themes for your MapLibre GL Web app. [Theme customizer](https://maplibre-theme.pentatrion.com/)
- [simplespec-to-gl-style](https://github.com/mapbox/simplespec-to-gl-style) - Converts GeoJSON styles with [simplestyle-spec](https://github.com/mapbox/simplestyle-spec/) to a MapLibre GL Style.
- [Stipple](https://github.com/francoisbl/stipple) - A library with an [interactive playground](https://stipple.pages.dev/) for generating hatches, dots, grids, crosshatches, text and custom SVG fill patterns for MapLibre GL JS.
- [Styl](https://github.com/navidnabavi/styl) - A fast, opinionated linter, validator, and formatter for Mapbox GL and MapLibre GL style JSON files, written in Rust
- [turf](https://turfjs.org/) - provides advanced geospatial analysis tools.


## Development Tools Plugins

- 💙 [maplibre-gl-inspect](https://github.com/maplibre/maplibre-gl-inspect) - Adds an inspect control to view vector source features and properties.
- [geowright](https://github.com/geowright/geowright) - Grey-box Playwright testing for MapLibre canvas maps: query rendered features by layer and id, assert on them, and click or drag through real input. [docs](https://geowright.dev) · [npm](https://www.npmjs.com/package/geowright)
- [mapbox-gl-fps](https://github.com/MazeMap/mapbox-gl-fps) - A frames-per-seconds GUI control and measurer with statistic report output.
- [mapbox-gl-framerate](https://github.com/mapbox/mapbox-gl-framerate) - A frame rate control to evaluate map rendering performance.
- [mapgrab](https://mapgrab.github.io/) - A tool for creating end-to-end (e2e) map tests using popular testing frameworks like Playwright, Cypress, and Selenium.

<!-- [JAVASCRIPT-PLUGINS]:END -->

## Map/Tile Providers

- 💙 [MapLibre Demotiles](https://github.com/maplibre/demotiles) - A simple, XYZ MVT tileset for demonstration projects.
- [**Amazon Location Services**](https://aws.amazon.com/location/)
- [**Azure Maps**](https://azure.microsoft.com/en-us/products/azure-maps)
- [DeltaBreen](https://maps.deltabreen.eu/) - Hosted OpenStreetMap vector and raster tiles with MapLibre styles, a style designer, geocoding and routing.
- [Esri](https://developers.arcgis.com/maplibre-gl-js/)
- [Geoapify](https://www.geoapify.com/map-tiles/)
- [Geofabrik](https://www.geofabrik.de/maps/vectortiles.html)
- [HERE](https://www.here.com/docs/bundle/vector-tile-api-developer-guide/page/README.html)
- [**JawgMaps**](https://www.jawg.io/)
- [LatLng](https://www.latlng.work/free-maps-api/) - MapLibre-compatible OSM vector tiles, map styles, and static maps.
- [Loadamap](https://loadamap.com/maplibre-tiles) - Hosted worldwide OpenStreetMap vector and raster tiles with MapLibre styles, plus terrain, geocoding and static maps.
- [Mapbox](https://www.mapbox.com/)
- [MapIron](https://mapiron.com/docs/maplibre) - Hosted OpenStreetMap vector and raster tiles with MapLibre styles, plus static map images and geocoding, on plans with hard monthly caps.
- [MapMetrics GL / MapAtlas](https://mapatlas.eu) - Mapbox GL style-spec compatible mapping service with built-in MVT tiles, geocoding, routing, and search. [GitHub](https://github.com/MapMetrics/mapmetrics-gl)
- [Mapricot](https://mapricot.com/features/map-tiles/) - Free map tiles from OpenStreetMap in six MapLibre styles, plus geocoding, places, and routing APIs.
- [MapScale](https://mapscale.io/) - Hosted Thailand MapLibre styles and OpenMapTiles-profile vector tiles with Thai/English geocoding, autocomplete, routing and static maps.
- [Mapterhorn](https://github.com/mapterhorn/mapterhorn) - Free, open, regularly-rebuilt global elevation (Terrarium-encoded) tile source.
- [MapTiler](https://www.maptiler.com/)
- [Maptoolkit.com](https://www.maptoolkit.com/) - Maptoolkit Enterprise
- [Maptoolkit.org](https://www.maptoolkit.org/) - Maptoolkit Community License, free vector tile provider
- [MarineCharts](https://marinecharts.io/) - Nautical chart vector tiles and ready-made MapLibre styles built from official NOAA
  and Canadian Hydrographic Service ENCs, covering US and Canadian coastal waters and the Great Lakes. Works with MapLibre GL JS
  and MapLibre Native. [docs](https://marinecharts.io/docs) 
- [Mercator](https://mercator.blue/) - Gridded earth data (weather, ocean, air quality, elevation) as value-encoded Web Mercator tiles, with an open-source MapLibre SDK for colormapped rasters, wind and current streamlines, arrows and contours.
- [**Mierune**](https://www.mierune.co.jp/?lang=en)
- [NIMBO](https://docs.nimbo.earth/tutorials/maplibre/) - Monthly satellite basemaps via TMS, with global 10 m Sentinel-2 mosaics and, where available, 2.5 m RGB imagery derived by super-resolution. The MapLibre GL JS demo runs without an account.
- [OpenFreeMap](https://openfreemap.org/)
- [OSM Americana Community Vector Tile Server](https://tile.ourmap.us/)
- [Protomaps](https://protomaps.com/)
- [RRevX Maps](https://rrevx.com/maps/) - Vector tiles, OSRM-compatible routing (car and motorcycle) and Thai/Lao/English place search for Thailand and Laos, with a MapLibre-ready style and a free monthly tier.
- [Seamap](https://openwaters.io/charts/seamap) - Open source nautical chart tiles and MapLibre style, rendered weekly from OpenStreetMap seamark data.
- [Seascape](https://openwaters.io/charts/seascape) - Open source global bathymetry tiles with a ready-made nautical style.
- [Stadia Maps](https://stadiamaps.com/)
- [TomTom](https://www.tomtom.com/products/maps/)
- [Tracestrack Maps](https://tracestrack.com/)
- [Tuiles en Liberté](https://tuiles.enliberte.fr/)
- [Versatiles](https://versatiles.org/) - Free vector tile provider based on the [shortbread](https://shortbread-tiles.org/) specification

**In bold**: Members of the [MapLibre Sponsorship Program](https://maplibre.org/sponsors/)

## Tile Servers

- 💙 [Martin](https://github.com/maplibre/martin) - A PostGIS, MBtiles and PMtiles tile server with support for tile generation and mbtiles tooling.
- [BBOX Server](https://github.com/bbox-services/bbox) OGC API compliant (features, maps, assets, processes, routing) server written in Rust.
- [chiitiler](https://github.com/Kanahiro/chiitiler) - chiitiler - "Tiny MapLibre Server" is alternative to Tileserver GL, designed to runs on serverless infrastructures. [demo](https://spatialty-io.github.io/chiitiler-demo/)
- [Headless Node Renderer](https://github.com/ConservationMetrics/mapgl-tile-renderer) - Headless Node.js MapGL renderer for generating MBTiles with styled raster tiles.
- [mvt server](https://github.com/mvt-proj/mvt-rs/tree/main) A simple and high-speed vector tile server (and more) developed in Rust, using the Salvo web framework.
- [TileServer GL](https://github.com/maptiler/tileserver-gl) - Vector tile server from MBTiles archives + server-side raster creation with MapLibre GL native.
- [Versatiles](https://versatiles.org/) - [Node](https://github.com/versatiles-org/node-versatiles-server) and [Rust](https://github.com/versatiles-org/versatiles-rs) implementation of the versatiles tile server

## Utilities

- ✅ [geojson-vt](https://github.com/maplibre/geojson-vt) - Slices GeoJSON into vector tiles on the fly in the browser; used by MapLibre GL JS.
- ✅ [vt-pbf](https://github.com/maplibre/vt-pbf) - Serializes MVT to binary protobufs in JavaScript; used by MapLibre GL JS.
- ✅ [mvt-cpp](https://github.com/maplibre/mvt-cpp) - C++ library for decoding MVT files; used by MapLibre Native.
- ✅ [maplibre-java](https://github.com/maplibre/maplibre-java) - GeoJSON and Turf utilities in Java; used by MapLibre Native for Android.
- 💙 [vtvalidate](https://github.com/maplibre/vtvalidate) - Checks whether a vector tile contains valid geometries.
- 💙 [geojson-cpp](https://github.com/maplibre/geojson-cpp) - C++ library for converting GeoJSON into geometry.hpp types.
- 💙 [geometry.hpp](https://github.com/maplibre/geometry.hpp) - C++ geometry types.
- 💙 [earcut4j](https://github.com/maplibre/earcut4j) - Java implementation of the earcut polygon triangulation library.
- 💙 [Spatial K](https://github.com/maplibre/spatial-k) - Kotlin Multiplatform libraries for working with geospatial data.
- 💙 [MapLibre Agent Skills](https://github.com/maplibre/maplibre-agent-skills) - Community-maintained agent skills that help AI coding assistants write MapLibre GL JS code.
- [Arabic Map Labels Lab](https://taza-ae.github.io/arabic-map-labels-lab/) ([Code](https://github.com/taza-ae/arabic-map-labels-lab)) - Compare Arabic and bilingual labels in MapLibre GL JS with browser text using twelve Dubai place names.
- [GisBuilder](https://github.com/ignaciofagian/gisbuilder) - Open source web GIS app builder for MapLibre GL JS: a configuration-driven viewer with widgets and layout themes, a visual builder, and a converter for ArcGIS Web AppBuilder apps.
- [Libre-studio](https://github.com/BleenIT/libre-studio) - A web-based management layer for Maplibre Martin, allowing the management of map sources, sprites and font glyphs, for ready-to-use custom maps.
- [Map Studio](https://devenzi.com/map-studio.html) ([WordPress.org](https://wordpress.org/plugins/devenzi-map-studio/)) - Free WordPress plugin that puts MapLibre GL JS maps on OpenFreeMap tiles into any site, with a full-screen editor for places, areas and routes, a store finder and 3D buildings. No API key.
- [MapBlockly](https://mapblockly.github.io/) - MapBlockly is a simple and fun way to learn and build Map with Blockly using MapLibre.
- [Mapforge](https://mapforge.org) - Open Source map vector layer editor with live collaboration and sharing. Uses MapLibre GL JS.
- [MapInventor](https://mapinventor.github.io/) - MapInventor is the visual language built on top of MapBlockly.
- [MapLibre MCP Server](https://github.com/CodeStorm-Hub/maplibre_mcp) - All-in-One Model Context Protocol (MCP) server for MapLibre WebGL, Native C++, Flutter widgets, PMTiles archives, and Martin Rust tile servers.
- [Planisfy](https://github.com/giseity/planisfy) - Self-hostable platform layer for MapLibre workflows, including styles, vector tiles, API keys, usage tracking, jobs, routing/geocoding integrations, and map service operations.
- [QGIS2VectorTiles](https://gallpeters.github.io/QGIS2VectorTiles/) - An end-to-end QGIS plugin that exports styled projects into a complete, efficient MapLibre package (tiles, style sheets, sprites, glyphs, and a ready-to-use web viewer) with tight data-style coupling, guaranteeing the output contains only the required data and styling.
- [terrain-viewer](https://terrain-viewer.iconem.com/) - Explore, compare and tune terrain DTM visualization, with interactive hillshading, color-relief, contours, basemap as well as terrain analysis (slope, curvature, TPI, TRI, roughness etc) and relief visualization (Sky View Factor, openness, Local Relief Model).
- [tilefeed](https://github.com/muimsd/tilefeed) - PostGIS vector tile pipeline — generates MBTiles via Tippecanoe with incremental updates via PostgreSQL LISTEN/NOTIFY.
- [TileJSON vector layer zoom range check](https://kit.chcbz.net/tools/tilejson-vector-layer-zoom-check/) - Local browser preflight for vector sources: compares declared layer zoom ranges with the tileset range before using the source in a map.
- [Ultra](https://overpass-ultra.us/) - A web-based IDE for making maps with MapLibre, supporting a variety of query & file types such as Overpass, ohsome, GeoJSON, KML, and more. [docs](https://overpass-ultra.us/docs)
- [Vector Tile Inspector](https://marinecharts.io/tools/vector-tile-inspector) - Free in-browser viewer for MVT and PMTiles: load a tile URL and inspect layers, features and properties on a MapLibre map.
- [Vector Tile Lab](https://github.com/spider-hand/vector-tile-lab) - An interactive sandbox to tune vector tiles.


## Users

- [Ace](https://bdlucas1.github.io/ace) - Free on-course golf scorecard app uses OpenStreetMap data to provide course diagrams, distances, and elevations. Runs entirely in the browser on your mobile phone using MapLibre GL JS.
- [Adrenalin Spots](https://adrenalinspots.com) - World map of where to go kitesurfing, surfing, skiing, climbing, diving, sailing and more in each month, built with MapLibre GL JS and OpenFreeMap.
- [AdventureLog Client](https://github.com/DesarrolloAntonio/AdventureLog-Client) - Open-source Android client for the self-hosted AdventureLog travel journal, with your places and trips on a map. Built with MapLibre Compose and OpenFreeMap tiles.
- [AI Power Atlas](https://amir-h-rassafi.github.io/ai-power-atlas/) ([Code](https://github.com/amir-h-rassafi/ai-power-atlas)) - Open-data world atlas of the global AI build-out: stack layers from electricity and compute campuses to chips, models, and demand, paired with a timeline-driven MapLibre GL JS site and news explorer covering global adoption and daily geo-pinned shifts. Static GitHub Pages site built with MapLibre GL JS and d3-geo.
- [ailiste](https://ailiste.app) - Free map of new builds in Cyprus: each building with its developer and every listing for it, many photographed on site with the date and the construction stage seen there, over a choropleth of asking prices per m² by district. Built with MapLibre GL JS on CARTO basemaps and Land Registry district polygons; a multilingual static Astro site.
- [Animaps](https://animaps.ai/) - Animated map videos in the browser: type a prompt or build steps, preview live and export MP4. Routes, historical borders and a 3D globe, drawn with MapLibre GL JS in the editor and on the render servers.
- [ArgenFields](https://www.argenfields.com/en) - Map of farmland in Argentina, the United States, Uruguay and Brazil: official parcels, soil, flood and crop layers, farms for sale and 3D terrain. Built with MapLibre GL JS and PMTiles.
- [Atlas](https://www.transitatlas.fyi) - Free web map of how often transit is scheduled to run across every agency in a region, built from public transit schedule data and MapLibre GL JS.
- [autobahn-karte.de](https://autobahn-karte.de) - Atlas of the German Autobahn network: every motorway as a strip map with kilometre posts, junctions, rest areas, EV charging and fixed speed cameras, built with MapLibre GL JS and OpenFreeMap on OpenStreetMap data.
- [Balio](https://balio.ch) - Building and zoning regulations of Swiss municipalities and parcel-level development potential for real estate, rendered with MapLibre GL JS and PMTiles.
- [biblical-atlas](https://biblical-atlas.geiser.cloud/) ([Code](https://github.com/GeiserX/biblical-atlas)) - Bible atlas in Spanish where the map and the timeline follow one date: pick a year and see who was alive, where they were and what was happening. Every fact links to its source, and places whose location is uncertain are drawn as areas or candidates. Static site built with MapLibre GL JS.
- [Bike Job Board](https://bikejobboard.com) - Map and list of bicycle industry jobs worldwide, with radius and map-area search. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Biking Network](https://biking.network/gpx/) - Free GPX editor and route planner for cyclists: routing runs in the browser, climbs are coloured by gradient, and a route can be flown over in 3D terrain. No account needed. Built with MapLibre GL JS on OpenFreeMap tiles, with Mapterhorn terrain.
- [BinaSmart 3D Map](https://bina.et/map/) - Free 3D map of Addis Ababa, Ethiopia, in Amharic and English: 70+ landmarks modelled in 3D, terrain, voice directions, transit and pharmacies, and it works offline. Built with MapLibre GL JS, PMTiles and three.js custom layers.
- [Boutiqo](https://boutiqo.co/cities) - Free map of boutique hotels in European cities, with each city's neighbourhoods outlined and a note on how quiet their streets are at night. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Cartes](https://cartes.app) — French alternative to Google Maps based on a fully open source stack
- [Casa × Truth](https://casaxtruth.eu/en/) - Free public check of any address in Spain from official data: flood zones, noise maps, radon, seismic hazard and a 3D sun and shadow simulation of the building and its neighbours, in Spanish, English, German and Finnish. The flood and noise map is built with MapLibre GL JS on OpenFreeMap tiles, and the 3D shadows with three.js; no account.
- [Castlemap](https://thecastlemap.com) - Interactive night-map of thousands of castles, fortresses and palaces worldwide, generated from Wikidata. Built with MapLibre GL JS on OpenFreeMap tiles; free castle dataset as GeoJSON/CSV.
- [Climate Action Navigator](https://climate-action.heigit.org/) - Interactive dashboard that translates high-resolution geospatial data into neighborhood-level insights for targeted urban climate action.
- [conv.earth](https://conv.earth/) - Free in-browser GIS file converter and viewer. Converts Shapefile, GeoJSON, KML, GeoPackage, GPX and more locally via WebAssembly and previews the data on a MapLibre GL JS map; files stay on the device.
- [CoworkingView](https://coworkingview.com/en) - Directory of shared workspaces and private offices in cities such as Berlin, Madrid, Barcelona, London and Amsterdam. The listing pages pair a result list with an interactive map built with MapLibre GL JS on OpenFreeMap vector tiles, and results can be narrowed to the visible map area.
- [CrimesLog](https://crimeslog.com) - Crime statistics and trends for US, UK and Canadian neighbourhoods, mapped.
- [Draw My Loop](https://drawmyloop.com/en) - GPS art route planner: draw a shape, type a word or trace an image, and get a running or cycling route on real streets with GPX export. Built with MapLibre GL JS, Leaflet and OpenFreeMap.
- [Earth Marquee](https://earthmarquee.com) - 3D model of the whole Earth in the browser, with OpenStreetMap buildings, the real positions of the sun, moon and stars, and live weather for every city. Built with MapLibre GL JS (globe) and three.js custom layers on OpenFreeMap tiles.
- [Earth Plotter](https://earthplotter.org) ([Code](https://github.com/stemanfredi/earth-plotter)) - Free map of the world's land and sea from open data: relief, depth shading, isobaths and seamarks, in one static page with no account or key. Measure and draw on it, export the view as GIS data, and save areas for offline use. Built with MapLibre GL JS on OpenFreeMap tiles.
- [EarthLiveMap](https://earthlivemap.com) - Free live map of earthquakes, wildfires, tropical cyclones, floods, volcano alerts and tsunami messages worldwide, updated every minute from official sources such as USGS, NASA FIRMS and NOAA. Every event and every country, region and city has its own page, in many languages. Built with MapLibre GL JS.
- [EarthPane](https://earthpane.com) - Free live 3D globe of public real-time data: flights, ships, satellites, lightning, earthquakes, wildfires and weather, with the source named on every layer. Built with MapLibre GL JS.
- [eatlocal](https://eatlocal.dk) - Independent guide to restaurants, bakeries, brunch places and bars in the four largest Danish cities, in Danish and English. Places are plotted with MapLibre GL JS, and addresses, coordinates and opening hours come from OpenStreetMap.
- [Emergency Monitor](https://emergencymonitor.app/en/) - Free live map of emergency service calls, weather warnings, earthquakes and emergency numbers per country, from official open data, in Dutch, English, German and French. Built with MapLibre GL JS on OpenFreeMap tiles; no account.
- [Enigma Atlas](https://enigmaatlas.com) - Bilingual (EN/ES) atlas of about 700 documented haunted places, cryptids, legends and UFO cases, each with a dated chronology, cited sources and the sceptical explanation. Built with MapLibre GL JS on OpenFreeMap tiles.
- [EVStationData](https://evstationdata.com/map) - Map of public EV charging stations in Europe, North America and beyond, with plugs, power, prices and live status where reported. Filter by plug or power, no account needed. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Famxplor](https://famxplor.com/), interactive world map of activities for family vacations, powered by MapLibre with [Svelte MapLibre](https://github.com/dimfeld/svelte-maplibre)
- [Flitsmeister](https://www.flitsmeister.com/) - Navigation app for Android and iOS, with real-time traffic information. Uses MapLibre Native, MapLibre Navigation.
- [Flyprint](https://flyprint.org) - Map of every flight you have taken, on one globe, with the path the aircraft really flew where it was recorded and a replay of the years. Import from screenshots, e-tickets or other flight logs; no account needed. Built with MapLibre GL JS.
- [Follow the Sun](https://followthesun.app) - Live map of where the sun is out right now and up to three days ahead, hour by hour, worldwide, for phones, Apple Watch, Apple TV and the web. Built with Flutter and flutter-maplibre.
- [Fuelconomy](https://fuelconomy.com) - Free map of fuel prices at filling stations in twelve European countries, from official government data, with country, city and border-crossing comparisons. Built with MapLibre GL JS on OpenFreeMap tiles.
- [GeoLens](https://github.com/geolens-io/geolens) - Self-hosted geospatial catalog and map builder. Map editing and shared maps run on MapLibre GL JS. [demo](https://demo.getgeolens.com)
- [GeoMetrikks](https://geometrikks.dev) ([Code](https://github.com/GilbN/geometrikks)) - Self-hosted reverse-proxy log analyzer and live map built with MapLibre GL JS. Plots GeoLite2 traffic as clusters, a heatmap, CrowdSec bans and live routes on flat or globe views with CARTO tiles and optional Esri imagery.
- [Google Maps Driving Simulator](https://drive.getbutterfly.com/) - Free browser-based 3D car, bus and train driving simulator on real-world OpenStreetMap data, built with MapLibre GL JS and Three.js.
- [Gramps Web](https://www.grampsweb.org/) ([Code](https://github.com/gramps-project/gramps-web)) - Modern web app for collaborative genealogy and family history research. Features interactive vector maps with location pins, time filters, and historical map overlays. Migrated from Leaflet to MapLibre GL JS in the [v25.7.0 Release](https://github.com/gramps-project/gramps-web/releases/tag/v25.7.0) for performance reasons.
- [GroundwaterCast UK](https://groundwatercast.com) ([Code](https://github.com/dominicm2023/groundwatercast-uk)) - Daily probabilistic groundwater forecasts for 1,300+ monitored boreholes in England, built entirely on open data. Uses MapLibre GL JS for the national borehole explorer and landing-page map.
- [Grundradar](https://grundradar.de/) - Free German land-parcel due-diligence tool using MapLibre GL JS to combine cadastral context, official land values, planning constraints, and environmental risk checks from public data.
- [Guelph Bike Parking](https://guelph.bike/) ([Code](https://github.com/guelph-maps/guelph-bike-parking)) - Bicycle maps for Guelph, Ontario, Canada. MapLibre GL JS renders the city’s cycling basemap from a single PMTiles file that the browser can save for offline use.
- [H1DR4 Public Incident Map](https://h1dr4.dev/map) - Free map for browsing reported incidents and inspecting public case files with source-linked timelines. Uses MapLibre GL JS on OpenFreeMap tiles.
- [Hallar](https://hallar.fi) - 3D indoor maps built on the OGC Indoor Mapping Data Format with floor-by-floor routing and 3D level transitions, opened from a QR code in the browser with no app. Built with MapLibre GL JS ([demo](https://hallar.fi/map/demo-mall?tour)).
- [HancutLog](https://hancutlog.app/en) - Free map of real-world K-drama filming locations in Korea, with notes on each scene, directions, and walking and transit course guides in English, Japanese, Traditional Chinese and Korean. Built with MapLibre GL JS on a self-hosted Protomaps PMTiles basemap (OpenStreetMap data).
- [HeatmapSEO](https://heatmapseo.com) ([Code](https://github.com/BennettBlackCode/heatmapseo)) - Open-source local SEO tool that maps a business's Google Maps rank at every point on a grid as a color-coded heatmap. It is built with MapLibre GL JS on OpenFreeMap tiles.
- [Herb Atlas](https://herbatlas.fyi) ([Code](https://github.com/tinykite/herb-atlas)) - Collaborative project mapping medicinal herb farms with a focus on sustainable + regenerative practices.
- [HIFLD Next](https://hifld.publicenvirodata.org) ([Code](https://github.com/Public-Environmental-Data-Partners/hifld-next)) - Free catalog of US infrastructure datasets from the Homeland Infrastructure Foundation-Level Data (HIFLD) collection, maintained by Public Environmental Data Partners. Each dataset can be previewed on a MapLibre GL JS map drawn from PMTiles vector tiles and downloaded as GeoParquet; also served through OGC API - Features and an MCP server.
- [HoopSatellite](https://hoopsatellite.com) - Free map of basketball courts and gyms, from OpenStreetMap, official open data and that a detector found in aerial photos, with a page per court, town and country. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Hory.app](https://hory.app) — Web/iOS/Android app for logging mountain summit visits, backed by a database of 350,000+ mountains worldwide. Uses MapLibre GL JS for online and offline maps.
- [House Planner](https://app.homedesignsai.pro) ([Code](https://github.com/egmalt/house-planner)) - Self-hosted planner for a private house: the true-scale floor plan is overlaid on satellite imagery with MapLibre GL JS, geo-referenced by the plan origin and rotation, with the parcel boundary from GeoJSON.
- [huckepack](https://huckepack.me) - Free guide to official long-distance hiking trails: one page per trail with its official stages, terrain, climate by month, water points and places to sleep, every figure naming its source. Trail maps built with MapLibre GL JS, maplibre-contour and OpenFreeMap tiles on OpenStreetMap data; a static Astro site.
- [Israel Hiking Map](https://israelhiking.osm.org.il) has maps, route planning, and travel information for Israel.
- [kanari](https://kanari.io) ([Code](https://github.com/vria-consulting/vria-fire-detect)) - Free near-real-time world map of wildfire ignitions: NASA FIRMS, GOES and Meteosat MTG hotspots clustered into fire events, AI-verified witness reports, live firefighting aircraft (ADS-B), one permanent page per significant fire. MapLibre GL JS on CARTO/OSM tiles; open data CSV (CC BY 4.0), REST API and MCP server, in 4 languages.
- [Kibana](https://github.com/elastic/kibana#kibana), a browser-based analytics and search dashboard for Elasticsearch has migrated to [MapLibre](https://github.com/elastic/kibana/issues/108742)
- [Klaps](https://klaps.space) ([Code](https://github.com/klaps-hq/klaps.space)) - Non-commercial, open-source guide to special screenings and classic films in Polish art-house cinemas. MapLibre GL JS on CARTO basemaps draws a map of every cinema in the guide and a location map on each cinema page, next to the screening listings.
- [Kololoop](https://kololoop.com) - Road cycling route generator: pick a start, distance and climbing limit and get a loop on paved roads, coloured by gradient. Generating routes is free, no account needed. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Kurviger](https://kurviger.com/) - Motorcycle Routeplanning and Navigation app for Android and iOS. Uses MapLibre Native, MapLibre Navigation.
- [Lifeline](https://xls101.github.io/lifeline/) ([Code](https://github.com/xls101/lifeline)) - Free interactive 3D humanitarian globe and urban relief observatory built with MapLibre GL JS on OpenFreeMap tiles, featuring a custom WebGL casualty point cloud weighted by OpenStreetMap buildings and client-side evacuation routing; no account.
- [Lifemap](https://lifemap.org.uk/) - Independent, non-commercial map of Office for National Statistics life expectancy and healthy life expectancy across UK councils, with 95% confidence intervals, trends, postcode lookup and a page per council. MapLibre GL JS paints a single choropleth on ONS boundaries with no basemap, in a colour-blind-safe ColorBrewer palette, beside a keyboard-accessible table view. Free, no account; open CSV/JSON downloads under the Open Government Licence.
- [Live Atlas](https://www.liveatlas.earth) - Free interactive globe of live earthquakes, erupting volcanoes, cyclones, wildfires and tectonic plates, built on open data (EN/FR).
- [Livelines](https://livelines.app/london/) - Free live map of every London Tube, DLR, Elizabeth line and Overground train, with positions estimated from TfL arrival predictions and a 24-hour replay of recorded days. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Log Hobbs](https://loghobbs.com) - A pilot logbook app that fills itself in. It logs each flight when you land, counts your hours and currency under your own authority's rules, and scans your paper logbook in. The route map in its web app is drawn with MapLibre GL JS.
- [London Tourist Map](https://londontouristmap.com/) - Free interactive London tourist map with hidden gems, opening hours, ticket prices and themed maps. Built with MapLibre GL JS on OpenStreetMap data with Astro.
- [Looqate](https://looqate.app/) - Free toilet finder for accessible and Changing Places toilets in the UK and Ireland, built with MapLibre GL JS on OpenFreeMap tiles and OpenStreetMap data. Works offline, has an iOS app, and the toilet data is open (ODbL).
- [Lunira](https://lunira.app/en/) - Light planner for photographers: sun path and the shadows of buildings, trees and terrain for any place and time, in 2D and 3D, plus moon, Milky Way and the real horizon. Built with MapLibre GL JS on OpenFreeMap tiles; free for today, one-time purchase for all dates.
- [Malta Kings 3D World](https://www.maltakings.com/world) - Free interactive 3D terrain and building map of Malta, Gozo, and Comino with bus stops, wind-scored beaches, ferry terminals, and local businesses. Built with MapLibre GL JS on OpenFreeMap tiles and PMTiles; no account needed, with an MIT-licensed [open dataset](https://github.com/nexuslinkproductions/malta-gozo-open-data).
- [Map Animation Studio](https://map-animation.com/) - Browser-based map video editor built with MapLibre GL JS, with animated travel routes, camera moves and region highlights. [Illustrated route tutorial](https://map-animation.com/guides/animate-a-route).
- [Mapeak](https://mapeak.com) - a world wide navigation app that supports open data by uploading images to wikimedia and data to OSM. It has the fastest known map updates with offline maps which are updated on a daily bases and online maps that updates 3 times a day. It has planning capabilities, search and everything you need to enjoy the outdoors!
- [MapLibre Storytelling](https://github.com/digidem/maplibre-storymap) - a storytelling template using MapLibre GL JS which can be hosted as static HTML or using Node.
- [maplog](https://maplog.app) - Travel map app for iPhone, iPad and Android: every country, region and city you've visited, filled in from your photos or a Google Maps Timeline export. The flat map is MapLibre Native (via MapLibre React Native) on a bundled Protomaps PMTiles basemap, so it works offline.
- [Mappi Studio](https://mappi.studio) - An online map animation creator. Create cinematic travel routes, fly-over animations, and 4K map videos in your browser.
- [Maps of Ages](https://mapsofages.com/en/) - Free world-history map built on the original text of 92 historical sources: turn the year to see borders and events across the whole world, with atlases for World War I, Napoleon and the Age of Discovery. Built with MapLibre GL JS on its own historical border data.
- [Maps of Movies](https://mapsofmovies.com) - Free map of where films were really shot, scene by scene, next to where each story is set, with sources for each point. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Maps of Music](https://mapsofmusic.org) - Free map of where albums were recorded: the studios and cities in session order, with sources for each point. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Maptale](https://maptale.io/en) ([demo](https://maptale.io/en/tour/rinjani)) - Turns a recorded GPS tour (hike, ride or trip) into a cinematic 3D flight over satellite imagery and real terrain, stopping at the places where the photos were taken. Each tour is shared as a link that plays in any browser. Built with MapLibre GL JS 6 and terrain, with the photo pins drawn by a three.js custom layer; an Android app records the tours. Sample tours play without an account.
- [MapToNap](https://maptonap.com) - Site analysis maps and 3D site models for architects and urban designers: type an address and get figure-ground, land use, street hierarchy, sun and other analysis drawings. The site map is drawn with MapLibre GL JS on OpenFreeMap tiles.
- [melb.now](https://melb.now) - Free live 3D map of Melbourne's trams, trains and buses, with landmarks modelled in 3D, real terrain, and views from the driver's cab or the street. Built with MapLibre GL JS, OpenFreeMap tiles and custom WebGL 2 layers.
- [MerryMap](https://merrymap.co) - Crowd-sourced map of neighborhood Christmas-light displays across ten US metros, with a browsable city guide per metro. Built with MapLibre GL JS on OpenFreeMap tiles, runtime-restyled dark for night viewing.
- [MiCarril](https://micarril.com) - Free site for drivers in Spain: maps of driving schools compared by official exam results and of today's fuel prices. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Mountaya](https://mountaya.com) - Interactive 3D maps to understand, explore, and stay safe in the mountain.
- [Movie Scene Map](https://moviescenemap.com) - Interactive night-map of places where films and series were shot and where games, anime and manga are set, joined to the productions recorded at them. Every pin links back to its source: a Wikidata statement, a Wikipedia article or a published record such as a film archive, and the kinds are never mixed. Built with MapLibre GL JS on OpenFreeMap tiles.
- [MTL Explorer](https://github.com/mindalyze-com/mtl-explorer) ([demo](https://mtl-demo.mindalyze.com/mtl/)) - A self-hosted GPS track archive that uses MapLibre GL JS for 2D and 3D map exploration, activity replay, track analysis, and route planning.
- [NajamStanova.com](https://najamstanova.com/en/commute-map) - Long-term rental flats in Zagreb, Croatia, from agency websites and landlords, with a commute map that colours every neighbourhood by its door-to-door public transport time to a place you type. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Namazue Console](https://github.com/Hybirdss/namazue-console) - Japan-wide earthquake intelligence console with seismic intensity modeling, infrastructure impact assessment, and real-time P/S wave propagation. Built with MapLibre GL JS 5 + deck.gl 9. [demo](https://namazue.dev)
- [Navigation Atlas](https://navigationatlas.com) - Map and journey planner for Europe's rivers and canals, with locks, bridges and gauges.
- [Nesso](https://nesso.fit) - Home-hunting app. MapLibre GL JS draws an OpenStreetMap basemap from one PMTiles archive per city, district polygons, and H3 cells of walk times computed from OpenStreetMap data, loaded by viewport.
- [NukeSimulation.org](https://nukesimulation.org/) - Free 3D simulator of nuclear explosions: pick a place on the globe, stand on a street and see when the blast arrives. No account needed. Built with MapLibre GL JS on OpenFreeMap tiles, with the 3D city drawn in three.js.
- [NZ’s authoritative and open digital basemap service](https://github.com/linz/basemaps) for LINZ and the public is using [MapLibre](https://github.com/linz/basemaps/pull/1689)
- [On The Go Map](https://onthegomap.com) - A website for planning running and biking routes. Migrated to MapLibre
- [Open Participatory Mapping](https://arsalan-fard.github.io/Open-Participatory-Mapping/) ([Code](https://github.com/Arsalan-Fard/Open-Participatory-Mapping)) - For running participatory mapping (PPGIS) surveys to generate paper map surveys, digitize the answers into GIS data, and discuss the collective results in workshops around an interactive map. Built with MapLibre GL JS.
- [OpenHistoricalMap](https://www.openhistoricalmap.org/) – collaborative project to map the history of the world in detail, powered by MapLibre with maplibre-gl-leaflet
- [OpenStreetMap Americana Style](https://github.com/osm-americana/openstreetmap-americana#openstreetmap-americana-style) - A quintessentially American map style, powered by [MapLibre](https://github.com/osm-americana/openstreetmap-americana#technology-stack)
- [Otto Sensei](https://www.ottosensei.com/map) - World map of open jobs by city, built with MapLibre GL JS.
- [Outdoor Pitstop](https://outdoorpitstop.com/en-gb) - Benches, drinking water and public toilets for walkers and cyclists in 44 European countries, on one map built with MapLibre GL JS and OpenFreeMap tiles. Also iOS and Android apps.
- [Pacha](https://pacha.ubica.dev) ([Code](https://github.com/ubica-ecuador/pacha)) - Public gallery of live spatio-temporal Grafana dashboards (transit, air quality, earthquakes, ships, city sensors) whose kepler.gl maps draw their base maps with MapLibre GL JS.
- [Paddling Spots](https://paddlingspots.com) - Platform to share paddle spots, find rentals and explore locations on the map. Uses MapLibre and ngx-maplibre-gl.
- [Parselle](https://parselle.fun) - Free real estate game for iPhone and iPad: buy, rent out and trade real buildings with other players on a 3D map of New York, London, Paris, Rome, Berlin and Istanbul. Built with Flutter and MapLibre Native (via maplibre_gl) on OpenStreetMap data.
- [Pastlas](https://pastlas.com) - Free interactive historical world atlas and static reference pages built with MapLibre GL JS: year-by-year Cliopatria borders, toggleable OpenHistoricalMap inland borders, Mapzen shaded relief, Roman roads, trade routes, and Wikidata timelines.
- [Peripleo](https://github.com/britishlibrary/peripleo) - Reusable web map interface with configurable markers, filters, search and more. Open-source and runs on GH pages, all you need is a spreadsheet.
- [Pharos AI](https://conflicts.app) - Open-source real-time intelligence dashboard for geopolitical conflict tracking with interactive MapLibre-based geospatial visualization. ([Source Code](https://github.com/Juliusolsson05/pharos-ai))
- [Plantaube](https://plantaube.com) – A free Webtool to create custom urban maps and site plans out of OSM-data. Optimized for Urban Planners and Architects.
- [PlaySG](https://playsg.sg) - Map of every playground in Singapore (~2,300) for parents - shade, water play, age fit and ratings. MapLibre GL JS with weekly-refreshed OpenStreetMap data.
- [Port Arthur & Dalny](https://historyofdalian.com/en/karta/) - Interactive historical map of Dalian and Lüshun with archival map overlays, adjustable opacity, and place markers linked to historical notes. Built with MapLibre GL JS.
- [Pulsix Grid](https://pulsixenergy.ai/grid/map) ([Code](https://github.com/Zebrix-Group/pulsix-grid)) - Interactive MapLibre GL JS map of Texas transmission lines, substations and power plants with ERCOT forecasts and weather overlays.
- [Pumperly](https://pumperly.com) ([Code](https://github.com/GeiserX/pumperly)) - Open-source fuel price comparison and EV charging route planner. Features route planning, station clustering, and price color scales. Self-hostable.
- [Queering the Map](https://www.queeringthemap.com) ([Code](https://github.com/radical-data/queering-the-map)) - A crowd-sourced platform for anonymously pinning queer experiences on a global map.
- [Radatlas](https://radatlas.at) - Every named cycle route in Austria on one map, with stages, elevation profiles and GPX/TCX downloads. Geometry from OpenStreetMap, terrain and base map from Austrian open government data. Built with MapLibre GL JS and PMTiles; the pitched 3D view can be flattened for riders it makes queasy, and the site meets WCAG 2.2 AA.
- [Room TBA](https://room-tba.uplb.tools) ([Code](https://github.com/uplbtools/room-tba)) - Open-source campus room finder for a Philippine university with MapLibre GL JS, class schedules, transit routes, and offline PWA sync via PGlite.
- [roughMaps](https://roughmaps.pages.dev) ([Code](https://github.com/ACoci86/roughMaps)) - Free, open-source web app that redraws any place as a hand-drawn map in many looks, from watercolor to treasure map. MapLibre GL JS with OpenFreeMap tiles supplies the map and its shapes, and Rough.js draws them. Exports PNG, SVG, PDF and plotter files.
- [Rua de Cima](https://ruadecima.pt) - Free map of Portugal for home buyers, in Portuguese: house prices by parish from official statistics, and travel times from any address to schools, health care, transport and other services. Built with MapLibre GL JS on a self-hosted Protomaps PMTiles basemap.
- [sailplan.net](https://sailplan.net) - Free worldwide sailing cruise and passage planner with nautical charts, client-side Rust/WASM polar weather routing (GFS, ECMWF, waves), coastal anchorage shelter scoring, GPX track viewer, and offline PWA support. Built with MapLibre GL JS and Protomaps PMTiles on OpenStreetMap, OpenSeaMap, GEBCO, and EMODnet data.
- [SeichiLog](https://seichilog.app/en) - Free map of real-world anime locations in Japan, with notes on each scene, directions, and walking and transit course guides in English, Japanese and Korean. Built with MapLibre GL JS on a self-hosted Protomaps PMTiles basemap (OpenStreetMap data).
- [SharpMap](https://sharpmap.app/info), ultra-accurate 2D and 3D topographic mountain maps powered by MapLibre.
- [SinkMap PH](https://sinkmap-ph.vercel.app) ([Code](https://github.com/xmpuspus/sinkmap-ph)) - Compare land subsidence in seven areas in the Philippines with past flood extents on a MapLibre GL JS map.
- [SkyPollen](https://skypollen.com) - Live 3D map of pollen, smoke and bushfires, with particles carried by today's wind.
- [Slopie](https://slopie.app) - Free 3D map of more than 4,000 ski resorts in 69 countries: every run and lift on the real terrain, from OpenStreetMap data via OpenSkiMap. Built with MapLibre GL JS; the iOS app shows the same map.
- [Soho Houses Map](https://sohomap.cc) - Interactive world map of all 58 Soho House locations (open and upcoming) with city filters and nearby bookable hotels, powered by MapLibre GL JS and OpenFreeMap.
- [Star Ninja](https://stars.2pm.ninja/?ref=awesome) - Free web map for planning a stargazing outing. Shows light-pollution darkness bands, a short cloud forecast and the moonless hours for any spot. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Stories](https://getstories.app) - Self-guided audio walking and driving tours of US cities and roads. Tour pages draw the route and stops with MapLibre GL JS on OpenFreeMap tiles, and the iOS app shows the same map in a WebView.
- [StreetComplete](https://streetcomplete.app) — Easy to use mobile OpenStreetMap editor used for mapping in the field
- [TatraMap.eu](https://tatramap.eu/#/teren-3d), a 3D map of Tatra Mountains powered by MapLibre.
- [TectonicPlateMap.org](https://tectonicplatemap.org/) - Interactive Earth geophysics and seismology web app exploring all 52 tectonic plates (PB2002), fault boundaries, live USGS earthquakes, and active volcanoes. Built with MapLibre GL JS with offline vector tile support.
- [Tel Aviv 2035](https://tlvnext.com/?lang=en) ([Build Day code](https://github.com/benjddd/fable-build-day-tlv-2026)) - Independent 3D map of Tel Aviv-Yafo: every building at its recorded height on the municipality’s aerial photos (1997–2025), beside what building permits and statutory plans allow on the same ground. Built with MapLibre GL JS fill-extrusion on the city’s open GIS data; Hebrew and English, free, no account.
- [TERRA](https://meloza.app) - Interactive 3D GIS globe of natural scenic wonders paired with curated 9:19.5 vertical 4K mobile wallpapers and a live smartphone lock-screen preview. Built with MapLibre GL JS Globe projection and Terrarium 3D DEM elevation terrain (EN/ZH).
- [TERRA-OASIS](https://terra.statementflow.win) ([Code](https://github.com/wangguode/terra-world-travel)) - Open-source interactive 3D world explorer combining global terrain and globe navigation with physics-driven driving/flight modes and 3D Gaussian Splatting scene portals. Built with MapLibre GL JS, Three.js, and Cannon-es; runs in the browser with no account.
- [Tgirlmap](https://tgirlmap.com/) - Free map of trans-friendly nightlife (bars, cabarets, club nights and drag shows), from OpenStreetMap data plus hand-checked venues, with open data under the ODbL. Built with MapLibre GL JS on OpenFreeMap tiles.
- [The Wikipedia app for Android](https://github.com/wikimedia/apps-android-wikipedia) uses to display articles with coordinates.
- [Tickerkarte](https://tickerkarte.de) - Public police press releases from across Germany on one map, geocoded to street level where the release allows, with per-city, per-district and per-topic pages, RSS feeds and an embeddable widget. MapLibre GL JS on OpenFreeMap tiles, with official accident and crime statistics as toggleable layers.
- [Timeflies Today](https://timeflies.today) - Interactive globe of where the sun and moon are at any moment: twilight bands, solar eclipse coverage down to totality, lunar eclipses, sky view and sun path at street level. Each pixel computes its own sun altitude in a custom WebGL layer on MapLibre GL JS's globe; ephemerides computed with the astronomia library.
- [TopoLines](https://www.topolines.app) - Web tool that traces contour lines from real elevation data (a global bare-earth terrain model, plus national lidar in several countries) and exports them as SVG, PNG, DXF or GeoJSON. The editor's light and dark vector basemap runs on MapLibre GL JS with OpenFreeMap tiles.
- [Tourist Maps](https://tourist-maps.com/) - Free sightseeing maps of European cities, with numbered walking itineraries, a free/paid filter and embeddable maps, in five languages. About 150 cities prepared and released gradually, just over 50 live so far.
- [TravelerMap.net](http://travelermap.net), a website which allows to explore National Parks
- [UnveilMap](https://unveilmap.com/) - Free travel map app for Android: the world starts under fog and clears along the routes you record or import (Google Maps Timeline, GPX, Fog of World), with explored area, countries and regions. Built with Flutter and MapLibre Native (via maplibre_gl) on OpenFreeMap tiles; no account, data stays on the phone.
- [Utopia Map](https://github.com/utopia-os/utopia-map) - Collaborative map-based app for decentralized coordination and real-life networking. Built with MapLibre GL JS, it enables communities to create custom map instances with interactive layers for managing members, activities, and resources.
- [Vacation Weather Map](https://vacationweathermap.com/en/) - Free world map that shows where the weather fits your month, with filters for temperature, rain days, sea temperature and flight time. Built with MapLibre GL JS on its own vector tiles; five languages, no account, no cookies.
- [Velorki](https://velorki.com) ([Code](https://github.com/orkitec/velorki)) - Free, open-source bike route planner and ride recorder for Android, iOS and the web. Routes are computed on the device from OpenStreetMap data and drawn with MapLibre Native on the phone and MapLibre GL JS in the browser, through the Flutter binding, with an offline cycle map.
- [Via Nostalgia](https://vianostalgia.com) - Free heritage atlas and walking app: heritage places from OpenStreetMap and Wikidata, with walking routes, long trails, rivers and old photos. Built with MapLibre GL JS on OpenFreeMap tiles.
- [Vienna Living Map](https://viennalivingmap.com) - Free housing map of Vienna: hours of direct sun per address and floor, calculated in the browser from measured building heights, plus noise, green space, transit and summer heat. Built with MapLibre GL JS on self-hosted PMTiles; no account, no cookies.
- [VivaMap](https://vivamap.ch) - Quality-of-life map of every Swiss commune (tax, public transport, schools, noise, air quality, sunshine, nature, restaurants, healthcare) and every Dutch municipality ([vivamap.nl](https://vivamap.nl)). Scores are computed on an H3 hexagon grid and rendered with MapLibre GL JS, deck.gl and PMTiles on a static site.
- [VMFit](https://vmfit.me/) - Privacy-focused GPS activity tracker for Android, using MapLibre Native with self-hosted OpenStreetMap vector tiles for live activity tracking and recorded activity visualization.
- [Volan](https://volan.xtrslab.com/?lang=en) - Free browser game for driving across the whole of Slovenia on its real roads, from OpenStreetMap data. The map for choosing where to start is built with MapLibre GL JS on OpenFreeMap tiles, the driving view with Three.js.
- [Vremenar Weather](https://vremenar.tano.si), a cross-platform app to display weather conditions and forecast on a map. Using MapLibre Native.
- [Walkably](https://walkably.org) - Free walkability map of Europe: type any address and see how walkable it is. Every street is scored from OpenStreetMap data.
- [WalkStreet](https://walkstreetgame.com) - Free location-based game for Android, iOS and the browser: walk real streets and buy the real buildings around you, on a 3D map of OpenStreetMap buildings. Built with MapLibre GL JS and a Three.js layer.
- [What's On Miami](https://whatsonmiami.com/map/) - Free 3D map of Miami: OpenStreetMap buildings, live aircraft drawn with three.js at their real altitude, a beach mode with the sea right now, and 43 lost and standing landmarks. Built with MapLibre GL JS on OpenFreeMap tiles; no account.
- [What's On Vegas](https://whatsonvegas.com/map/) - Free 3D map of the Las Vegas Strip: OpenStreetMap buildings, every big hotel with what rooms cost each night, events and nightlife, and the planes and helicopters overhead drawn with three.js at their real altitude. Built with MapLibre GL JS on OpenFreeMap tiles; no account.
- [Where Boats Anchor](https://whereboatsanchor.com) - Free worldwide map of where boats anchored overnight, from AIS, with the wind each night. MapLibre GL JS with a PMTiles basemap and ocean depth contours, served from Cloudflare R2; no account.
- [Wildfire Intelligence](https://www.infrynetechworks.com/products/burnscar) - Compares satellite imagery from before and after a wildfire and maps the burn scar, with MapLibre GL JS drawing the split before-and-after map.
- [World Cloner](https://worldcloner.app) ([Code](https://github.com/lukas-k/world-cloner)) - Free browser tool that turns an area you draw on the map into a Minecraft: Java Edition world, with terrain, buildings, roads and water from OpenStreetMap data and elevation tiles. Built with MapLibre GL JS on OpenFreeMap tiles; open source, no account.
- [World Train Map](https://worldtrainmap.com) - Interactive atlas of over a thousand notable train routes worldwide, colour-coded by type on OpenFreeMap tiles. Built with MapLibre GL JS; free rail dataset as GeoJSON/CSV.
- [WorldSkiMap](https://worldskimap.com/) - Free 3D atlas of ski resorts worldwide with OpenStreetMap pistes and lifts, longest-run stats, snow forecasts, and multi-resort pass comparisons. Built with MapLibre GL JS on OpenFreeMap tiles, with an [open dataset and keyless API](https://github.com/shing19/worldskimap-open-data); no account.
- [Wynd's](https://wynds.com.au/) - Property research website in Australia with flood risk, bushfire risk and school zone maps built with MapLibre JS.
- [XCmap.ai](https://xcmap.ai) - Free outdoor map with places to stay for campers, paragliding takeoffs, hiking trails, surf spots and animated weather layers.
- [Yapmap](https://yapmap.cc) - Free, voice-controlled 3D world map: tap to talk and an AI guide flies the globe anywhere, drops pins, draws routes and narrates each place. Built with MapLibre GL JS 5, with deck.gl Tile3DLayer over Google Photorealistic 3D Tiles for close-up city dives. Runs in the browser, no account.
- [Zamin Earth](https://arkan-leki.github.io/ZaminEarth/) ([Code](https://github.com/arkan-leki/ZaminEarth)) - Free, open-source live weather map of the world: five weather satellites joined in the browser, radar, ten-day forecasts, tropical storms, airport visibility and the ISS with its live video. Built with MapLibre GL JS; no account and no server of its own.
- [Zasypani](https://zasypani.pl/osrodki) - Polish ski trip search with free 3D maps of 65 ski resorts: runs and lifts from OpenStreetMap data via OpenSkiMap, on Mapterhorn terrain. Built with MapLibre GL JS and OpenFreeMap; in Polish, no account.
- [Zornade](https://app.zornade.com) - Italian cadastral parcel intelligence platform aggregating 15+ public data sources (hydrogeological risk, real estate prices, demographics) into a per-parcel profile covering 85 million cadastral parcels, with a free REST API. Uses MapLibre GL JS.

## Demos / Examples

- 💙 [MapLibre Native Android Examples](https://github.com/maplibre/maplibre-native-android-examples) - Example code for MapLibre Native on Android.
- 💙 [MapLibre Android Auto Sample](https://github.com/maplibre/MapLibre-Android-Auto-Sample) - Sample app for using MapLibre with Android Auto and Automotive.
- [Expo MapLibre native + web demo](https://github.com/Jaza/expo-maplibre-native-plus-web-demo) - Demo Expo app using [maplibre-react-native](https://github.com/maplibre/maplibre-react-native) for native, and falling back to [react-map-gl](https://github.com/visgl/react-map-gl) with [maplibre-gl-js](https://github.com/maplibre/maplibre-gl-js) for web.
- [gta6-map](https://github.com/wesomitsu/gta6-map) - Neon 3D MapLibre GL JS styles with place pins and stays and food demos. [demo](https://wesomitsu.github.io/gta6-map/)
- [Merida 3D](https://merida3d.aracena.dev/) - Interactive 2D/3D cartography and architectural atlas of Merida State powered by MapLibre GL JS, Three.js, and PMTiles on Cloudflare Workers. [case study](https://aracena.dev/en/projects/merida-3d/)
