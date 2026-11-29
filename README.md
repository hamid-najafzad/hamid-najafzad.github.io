# EV Station Planner · Bexar County, Texas

Interactive map for siting Level 3 (DC fast) EV charging stations.

1. **Select n** candidate stations from the candidate set, ranked by traffic flow.
2. **Pick the best m of the n** with the first-stage model (budgeted maximum equity-weighted flow coverage), using a greedy or an exact solver.

Existing public DC fast stations (US Dept. of Energy data snapshot) are treated as already serving nearby roads.
Everything runs in the browser; there is no server.

Map data: © OpenStreetMap contributors, OpenFreeMap / OpenMapTiles; satellite imagery © Esri.
