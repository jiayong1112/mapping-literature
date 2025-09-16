# Shanghai Baby Literary Mapping Project

## Project Overview
This project extracts and maps all Shanghai locations mentioned in Wei Hui's novel "Shanghai Baby" (1999). The novel provides a rich geographic portrait of Shanghai in the late 1990s/early 2000s, capturing the city during its rapid modernization.

## Created Files

### 1. Data Files
- **`shanghai_baby_locations_extracted.json`** - Comprehensive structured data with categories, mentions, and context
- **`shanghai_baby_map_data.json`** - Geographic data with coordinates optimized for mapping
- **`shanghai_baby_locations.csv`** - Spreadsheet-friendly format for analysis

### 2. Visualization
- **`shanghai_baby_map.html`** - Interactive web map using Leaflet.js

## Key Statistics
- **85 total location references** found in the novel
- **43 unique locations** mapped with coordinates
- **11 mentions** - Most referenced location (Fudan University)
- **6 geographic clusters** identified

## Major Location Categories

### 1. Commercial Districts
- **Huaihai Road** (6 mentions) - Main commercial corridor, described as Shanghai's equivalent to Fifth Avenue
- **Nanjing Road** (2 mentions) - Famous shopping street
- **Huating Road** (3 mentions) - Trendy area for young people

### 2. Historic Areas
- **The Bund** (6 mentions) - Colonial waterfront with imposing European buildings
- **French Concession** (1 mention) - Former foreign settlement area

### 3. Modern Development
- **Pudong District** (6 mentions) - Newly developed area representing modern Shanghai
- **Lujiazui Financial District** (1 mention) - High-rise business center
- **Oriental Pearl TV Tower** (1 mention) - Iconic modern landmark

### 4. Educational Institutions
- **Fudan University** (11 mentions) - Most referenced location, where protagonist studied
- **East China Normal University** (1 mention)

### 5. Social Venues
- **Green Stalk Café** (9 mentions) - Central meeting place, protagonist's workplace
- **Cotton Club** (2 mentions) - Important social venue at Huaihai/Fuxing intersection

## Geographic Clusters

The locations form five main clusters:

1. **Huaihai Road Commercial Corridor** - Shopping and dining hub
2. **The Bund Historic Waterfront** - Colonial architecture and river views
3. **Pudong Modern District** - New development and skyscrapers
4. **Hengshan Road Dining District** - Restaurant and entertainment area
5. **Fudan University Campus** - Academic quarter

## Mapping Recommendations

### For Interactive Maps
1. **Base Map**: Use OpenStreetMap or Google Satellite imagery
2. **Markers**: Different colors/icons by location type:
   - Red: Landmarks and historic buildings
   - Blue: Streets and roads
   - Orange: Restaurants and cafés
   - Purple: Universities and schools
   - Green: Parks and gardens
   - Brown: Historic districts

3. **Features to Include**:
   - Popup windows with novel quotes
   - Marker sizing based on mention frequency
   - Walking tour routes connecting locations
   - Timeline slider for character movements through the city

### For Print Maps
1. Create separate maps for each geographic cluster
2. Include excerpts from the novel as callout text
3. Use vintage 1990s Shanghai imagery as background
4. Add legend showing location types and significance

### For Academic Analysis
1. **Temporal Mapping**: Track character movements chronologically
2. **Social Mapping**: Distinguish public vs. private spaces
3. **Cultural Mapping**: Identify foreign vs. Chinese cultural spaces
4. **Economic Mapping**: Show class distinctions through venue types

## Technical Implementation

### Web Map (Leaflet.js)
```javascript
// Center on Shanghai
const map = L.map('map').setView([31.230, 121.473], 12);

// Add markers with quotes as popups
locations.forEach(location => {
    L.circleMarker([location.lat, location.lng])
     .bindPopup(location.quote)
     .addTo(map);
});
```

### GIS Software (ArcGIS/QGIS)
1. Import CSV data as point layer
2. Symbolize by location type and mention frequency
3. Add Shanghai basemap layers
4. Create layout with legend and novel excerpts

### Data Analysis
- Use mention frequency to identify narrative importance
- Analyze spatial clustering patterns
- Compare novel locations to actual Shanghai development timeline
- Study representation of traditional vs. modern Shanghai

## Cultural Context

The novel captures Shanghai during its rapid transformation:
- **Traditional areas**: The Bund, French Concession represent old Shanghai
- **Modern development**: Pudong symbolizes new economic opportunities
- **Cultural spaces**: Universities, cafés show intellectual/artistic life
- **Commercial areas**: Department stores reflect consumer culture

## Future Extensions

1. **Comparative Analysis**: Map other Shanghai novels from different periods
2. **Character Tracking**: Follow protagonist's movements through the city
3. **Historical Overlay**: Compare 1990s locations to current Shanghai
4. **Multimedia Integration**: Add photos, audio, video of locations
5. **User-Generated Content**: Allow readers to add their own location interpretations

## Usage Rights

This mapping data is extracted from Wei Hui's "Shanghai Baby" for educational and literary analysis purposes. All location quotes remain copyright of the original author and publisher.