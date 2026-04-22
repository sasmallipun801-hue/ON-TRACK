<!DOCTYPE html>
<html>
<head>
    <title>Indian Railway Live - Free Version</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    
    <style>
        body { margin: 0; padding: 0; }
        #map { height: 100vh; width: 100vw; background: #262626; }
        .info-panel {
            position: absolute;
            top: 10px;
            left: 10px;
            z-index: 1000;
            background: white;
            padding: 15px;
            border-radius: 8px;
            font-family: sans-serif;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
    </style>
</head>
<body>

<div class="info-panel">
    <h2 style="margin:0">Rail India Live</h2>
    <p>Using Open-Source Maps (No API Key Required)</p>
    <div id="status">Ready</div>
</div>

<div id="map"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>
    // 1. Initialize the map and center it on India
    var map = L.map('map').setView([20.5937, 78.9629], 5);

    // 2. Add the Map Tiles (The visual look of the map)
    // We are using a 'CartoDB Dark' style because it looks professional
    L.tileLayer('https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png', {
        attribution: '&copy; OpenStreetMap &copy; CARTO'
    }).addTo(map);

    // 3. Add a sample Train Marker
    // In the next step, we will make this move using real data!
    var trainIcon = L.circleMarker([28.6139, 77.2090], {
        color: '#ffcc00',
        radius: 8,
        fillOpacity: 1
    }).addTo(map).bindPopup("<b>Train 12433</b><br>Location: New Delhi");

</script>
</body>
</html>
