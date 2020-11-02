# UESVON (UnrealEngine Sparse Voxel Octree Navigation)
### Overview
This plugin provides 3D navmesh generation, and pathfinding capabilities in UnrealEngine. It uses an octree data structure for the navigation data, and an A*-based pathfinding algorithm. 

The plugin is based on the article "3D Flight Navigation Using Sparse Voxel Octrees" by Daniel Brewer in Game AI Pro 3, and his related GDC talk.

[Game AI Pro 3 - Flight Navigation Using Sparse Voxel Octrees](http://www.gameaipro.com/GameAIPro3/GameAIPro3_Chapter21_3D_Flight_Navigation_Using_Sparse_Voxel_Octrees.pdf) 

[GDC Vault - Getting Off The Navmesh](https://www.gdcvault.com/play/1022016/Getting-off-the-NavMesh-Navigating)

### Status
The plugin is in alpha state. It is working and you can use it now, but there may be some bugs. If you find any, please create an [Issue](https://github.com/midgen/uesvon/issues).

Some code needs cleaning up, and a profiling/optimization pass. While in alpha state, I may break the API. If you stick to using the gameplay/BT tasks you shouldn't have any problems though.

### Basic Usage (Blueprint)
1. Install the plugin (either in your project or engine Plugins/ folder)
2. Enable Gameplay Tasks in your Project Settings
3. Add an SVONVolume to your level (this is the navigable bounds)
4. Add a SVONNavigationComponent to your AI Controller
5. Call the task _AI Task_ AITask_SVONMoveTo, or _Behavior Tree Task_ SVON Move To

### Code Usage
1. Install the plugin (either in your project or engine Plugins/ folder)
2. Add an SVONVolume to your level (this is the navigable bounds)
3. Create an instance of SVONPathFinderSettings (see [here](https://github.com/midgen/uesvon/wiki/SVONNavigation) for settings)
4. Create an FSVONNavPathSharedPtr to a new FSVONNavigationPath 
5. Create an instance of SVONPathFinder, passing an SVONVolume, and SVONPathFinderSettings in the constructor
6. Use the static method SVONMediator::GetLinkFromPosition to find valid SVONLinks (for your start and end position)
7. Call SVONPathFinder::FindPath, passing in the arguments you created in previous steps.

### Detailed Configuration
[SVONVolume](https://github.com/midgen/uesvon/wiki/SVONVolume)

[SVONNavigation Component](https://github.com/midgen/uesvon/wiki/SVONNavigation)

[BTTask SVON Move To](https://github.com/midgen/uesvon/wiki/SVONMoveTo)