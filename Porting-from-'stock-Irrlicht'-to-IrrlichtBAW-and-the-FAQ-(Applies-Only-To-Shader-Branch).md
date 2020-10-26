**1. Do I have to use shaders?**

Yes you do, every engine does, even stock Irrlicht does it for everything other than EMT_SOLID and EMT_TRANSPARENT* internally under the hood as SM 1.4 old ASM-style shaders.

****2. Where's EMT_* (E_MATERIAL_TYPE) from Irrlicht?****

Gone, forever. There's only 4 built-in shaders, a single texture albedo pass-through solid material and 3 variants of simple 1 channel output transparency, of which 1 is soon to be removed.

The built-ins are there for debug, only so you can see the basic geometry of a model and it's first texture.

Some but not all Asset (Mesh) Loaders may produce (often incomplete) shader code for their respective format's materials.

**3. Can I use this engine without learning shaders?**

No, now go back with your toys to the Unity or Unreal Blueprint sandbox.

**4. Why is my shader not compiling?**

Because you didn't put the correct `#version` directive at the top of your GLSL shader, IrrlichtBaW despite being an OpenGL framework only accepts preferably SPIR-V or more rarely Vulkan Dialect of GLSL.

**5. I have my shader but the object its drawing has disappeared.**

My best bet is that you're not passing down the Uniform Buffer Objects or push_constants which define the transformation matrices for your vertex shader.

**6. My shader is showing the wrong texture.**

Check your descriptor set object.

**7. Did you remove f32,s8,u8,s16,u16,s32,u32 just to mess with people and break compatibility on purpose?**

No I just felt that doing everything your own way (Irrlicht 1.8.4) including basic STL containers such as vector,string, etc. burdens the engine developer with their maintenance.
`stdint.h` should provide you with all the joy in the world across all major platforms.
If you need vector<> and string<> to perform well on small data sets with very frequent construction and destruction, please provide custom c++11 stateful allocators, not rewrite the entire container!

** 8. Why are the examples_tests not nicely documented in Irrlicht tutorial format? **

No time, but I guess you can start documenting them and once you figure out the first one and we'll join in?

** 9. I ported my OpenGL code to IrrlichtBAW's shader system, why is everything upside down?**

We use the `clip_control` extension to set up our 

** 10. I ported from Open Source Engine XYZ, why is everything without textures brighter and has less contrast? **

Because your old engine of choice probably completely fucked up SRGB support for texture input and framebuffer output, and as a result all the lighting and blending calculations were done in non-linear space.

Your engine had a bug that you've gotten used to.

** 11. Will you support BigEndian, Xbox, PS3?**

No, we're always aiming to support the new platforms we don't support yet, not tether ourselves to the old ones.

** 12. Will you support 32bit Operating Systems? **

Absolutely not, we rely and require 16byte aligned allocations and have no desire to deal with mixed-size pointers and `size_t`, especially now that new 32bit OS images and GPU driver releases are going extinct.

** 13. Where's the Android support? **

We're working on it (depends on Vulkan)

** 14. Where's the Mac and iOS support? **

Through MoltenVK once Android support is complete, you can thank Apple for that (sabotaging OpenGL and leaving half-baked OpenGL 4.1 drivers).

** 15. Where's platform XYZ support? **

There where you can find a contributor to IrrlichtBAW developing on that platform.

** 16. Will you support DXR, DX11, DX12, Metal, OpenGL ES, CUDA ? **

No, no, no, no, no, no.
But I wouldn't say no to contributions that would develop the OpenCL device.

** 17. Irrlicht supports 3d mesh format .xyz and texture format .abc why don't you? **

Because retro-fixing all existing loaders to thread-safe, fitting the new Asset Pipeline paradigm and optimized takes time, right now we're only focusing on getting .obj, .ply, .stl, and .x working for meshes and .jpg, .png, .dds, .ktx and .basis for textures.
COLLADA or the newer Khronos exchange format could be a nice addition.
But please please please, use the .baw format as it will cut your loading time by a factor of 4 to 100.

** 18. Do you support 32bit indices for mesh buffers? **

Yes we do, we support no indices (implicit ix buffer of 0,1,2,3,4,..), 16bit indices and 32bit indices. Just set the correct `E_INDEX_TYPE` in the `IMeshBuffer` and make sure you have a correct buffer hooked up to the `IMeshBuffer` as well (either of uint16_t or uint32_t).

** 19. Where's the GUI? **

It's gone, it was inefficient, heavily integrated with the old Irrlicht drawing methods and I don't have my own replacement for it.
Also I don't think a GPGPU/Rendering library should have a built-in GUI.
GUI's are complex and an entire field in themselves.
Use CEGUI, ImGUI, AntTweakBar or anything else, just make sure it batches its draw calls and can render everything from one GUI atlas/array back to front.
There's an `irr::ext::CEGUI` extension that you can use and see how its used (BRDFExplorer sample).

** 20. Why can't the engine automagically instance my nodes, can we have automatic instancing? **

NO, for best performance instance data needs to live in a contiguous memory array.

** 21. I get compile errors such as `target specific option mismatch`, `error: ‘dynamic_cast’ not permitted with -fno-rtti` ** 

Either for a magical reason you are missing some compile flags (especially the SSE3/AVX), or you're using the wrong project/make system.

** 22. What hardware do you support? **

AVX capable CPU, SSE4.1 will work for now, but not very long.
The GPU must support OpenGL 4.3 core profile, `ARB/EXT_direct_state_access`, `ARB_texture_storage`, `ARB_buffer_storage` and a few other minor extensions which have 99% coverage across even older GPUs (except for Mac OS).
Also the GPU must still receive driver updates from the manufacturer on your OS.

** 23. I get runtime errors and OpenGL errors when running the examples **

Are you running an Intel HD Graphics GPU on Windows which is more than 2 years old? If yes then blame Intel.
But seriously test with a different GPU and if the problem persists open an issue.

** 24. I get over 2000 warnings when compiling **

We know, we will fix them one day. If they bother you that much, please fix some, test and submit a pull request.

** 25. Where are the special Irrlicht scene node types such as Octree, Terrain, Water and Quake **

Gone, they were too specialized (Quake), too last-gen and inefficient (octree and terrain) and irrelevant (water) to be rewritten, tested and maintained for eternity.
I will accept pull requests to irr::ext:: of decent ports of such features (please use compute shader for terrain and octree).

** 26. Where are the software drivers? **

They're gone, its unreasonable to emulate features of even the most basic core-profile OpenGL 4.3 driver (trust me, I did a 5% OpenGL 3.3 core software emulator for a university project and it took ages), and I WILL NOT ADD a fixed function API (or API of any kind that the most rich advanced Vulkan device will not support).

**30. Where is Transform Feedback?**

Obsoleted, not available in Vulkan. 
For a good reason, see point #32.

**31. Will you implement predicated/conditional rendering?**

Obsoleted, not available in Vulkan.
Occlusion queries are a really bad idea for culling, even if done through conditional rendering.
Because the driver still has to set everything up and validate because the only commands affected are Draw,Dispatch,Clear and Blit.
Also you need one query per one condition, which inflates the number of drawcalls by a factor of 3 if you were to cull all objects like this.
As a side effect it would either break your batching and instancing or require to be too great granularity which would cease to be effective (one big query for all instances).
This is why you should use SSBOs (with atomics if you need exact pixel counts) to perform your culling all in one go, then transform (and compact) the results into an IndirectDraw buffer (and use the `indirect_parameters` extension for bonus points).

**32. Where are Atomic Counter Buffers?**

Obsoleted, ACBs are now really implemented as SSBOs.
They are relics of the past from DX10/OpenGL3.3 when hardware didn't have global atomic operations and SSBOs.
You can make append/consume buffers which perform far better when emulating your transform feedback with a compute shader, as you can compact your output in shared memory first before writing out to global, reducing atomic contention.
SSBOs can do everything ACBs can do and more!
(Most notably they allow you to use millions of individual counters at once and do more atomic operations than just increment,decrement,compare-and-swap and fetch)
[Look here on some performance of dynamically uniform counters and best performance practices when wanting to emulate ACBs or global lists.](https://github.com/buildaworldnet/IrrlichtBAW/wiki/Think-You're-Reducing-Atomic-SSBO-Op-Contention%3F-Think-Again)

**33. Where can I set my SSBO, UBO, Fragment Output, Attribute etc. bindings?**

In your GLSL shader source!

**330. What are all these obsoleted features still doing in the code?**

Haven't had time to replace them with these ultra modern things yet!
