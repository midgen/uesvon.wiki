# UESVON (UnrealEngine Sparse Voxel Octree Navigation)
This plugin provides full 3D navigation capabilities to your AI pawns in UnrealEngine. Alternatively, you could use the octree data structure for other purposes such as sensory occlusion etc. Contributors welcome.

### Status
The plugin is in alpha state. It is working and you can use it now, but there may be some bugs. If you find any, please create an [Issue](https://github.com/midgen/uesvon/issues).

Some code needs cleaning up, and a profiling/optimization pass. While in alpha state, I may break the API. If you stick to using the gameplay/BT tasks you shouldn't have any problems though.

### Basic Setup
1. Install the plugin (either in your project or engine Plugins/ folder)
2. Add an SVONVolume to your level (this is the navigable bounds)
3. Add a SVONNavigationComponent to your AI Controller or Pawn
4. Call the task AITask_SVONMoveTo, easiest by using the SVON Move To behaviour tree node

### Detailed Configuration
[SVONVolume](https://github.com/midgen/uesvon/wiki/SVONVolume)