



Because Unity 5.3 release change the way shaders are compiled and included into an AssetBundle , they actually can't be assigned on your material object after an AssetBundle uncompression .
The first step to solve this problem was to use this hack : 


							Material mat = o as Material;

							//ShaderCompiler
							mat.shader = Shader.Find(mat.shader.name); //hack to force 

This line was working inside the editor , but inside a built application ,  the shaders are still missed linked.
This is because the linking of shaders and materials are not included in the same way. In the editor , every shader and material are reachable (if they are located in your Assets project folder ) , but a build means to include just what you need in your scene ( what is assigned with your game objects in the beginning of the scene ) .
This is  problem for the Assets Bundle , because there are not exisiting in the beginning , and downloaded dynamically.
And this is why default material ( which is using default shading properties already included in the hack ) are still working on a built application.


## Local Solution
You have to put your shaders in your Resources folder. Then, build an app , and they will be reachable from your Assets Bundle.

## Local To Global Solution
Include your shaders on the Git repository. If you don't , others users won't be able to see your objects.
Build an app with all shaders included in the Resources folder. Sometimes , you have to reimport the shaders 
(rightclick on your shader in the editor ) if you use cg include shader file.


## Global Solution
Actually , we can't do anything except to wait new Unity version release (5.4?) , it's not supported and it's a problem inside the engine

## More Documentation
[http://forum.unity3d.com/threads/unity-5-3-beta-crashing-due-to-precompiled-shader-asset-from-an-old-unity-version.360857/](http://forum.unity3d.com/threads/unity-5-3-beta-crashing-due-to-precompiled-shader-asset-from-an-old-unity-version.360857/)

[http://forum.unity3d.com/threads/loading-assets-from-assetbundles-makes-assets-appear-pink-in-editor.326541/page-2#post-2412704](http://forum.unity3d.com/threads/loading-assets-from-assetbundles-makes-assets-appear-pink-in-editor.326541/page-2#post-2412704)
