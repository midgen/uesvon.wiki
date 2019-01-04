# UESVON (UnrealEngine Sparse Voxel Octree Navigation)
### Overview
This plugin provides 3D navmesh generation, and pathfinding capabilities in UnrealEngine. It uses an octree data structure for the navigation data, and an A*-based pathfinding algorithm. 

The plugin is based on the article "3D Flight Navigation Using Sparse Voxel Octrees" by Daniel Brewer in Game AI Pro 3, and his related GDC talk.

[Game AI Pro](https://www.gameaipro.com) || [GDC Vault - Getting Off The Navmesh](https://www.gdcvault.com/play/1022016/Getting-off-the-NavMesh-Navigating)

### Status
The plugin is in alpha state. It is working and you can use it now, but there may be some bugs. If you find any, please create an [Issue](https://github.com/midgen/uesvon/issues).

Some code needs cleaning up, and a profiling/optimization pass. While in alpha state, I may break the API. If you stick to using the gameplay/BT tasks you shouldn't have any problems though.

### Basic Setup
1. Install the plugin (either in your project or engine Plugins/ folder)
2. Enable Gameplay Tasks in your Project Settings (this requirement will be removed in future)
3. Add an SVONVolume to your level (this is the navigable bounds)
4. Add a SVONNavigationComponent to your AI Controller or Pawn
5. Call the task AITask_SVONMoveTo, easiest by using the SVON Move To behaviour tree node

### Detailed Configuration
[SVONVolume](https://github.com/midgen/uesvon/wiki/SVONVolume)

[SVONNavigation Component](https://github.com/midgen/uesvon/wiki/SVONNavigation)

[BTTask SVON Move To](https://github.com/midgen/uesvon/wiki/SVONMoveTo)