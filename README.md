# Topics-in-Rendering-3D-Computer-Graphics-
Course work from the UW Bothell Topics in Rendering (CSS552) course in the MSCSSE Program. Samples include custom shaders, advanced GPU programming and parallelization, and built-in Unity interfaces to test frameworks. All assignments were done in Unity version **[add version here]**.

# Overview
The course covers the programmable rendering pipeline from the ground up, starting with hand-written vertex and fragment shaders and ending with tessellation and geometry shaders. The nine projects build on each other. The transform and lighting infrastructure from the early assignments is reused by the shadow, reflection, post-processing, and tessellation projects. Each project has its own folder with a README that describes the implementation and shows screenshots and recordings of the results.

# Projects

| Project | Summary | Key concepts and skills |
|---|---|---|
| **MP1: Custom Shaders and Runtime Color Control** | A textured object rendered with a custom shader that applies an explicit object-to-world-to-view-to-clip transform chain. Objects are selected with the mouse at runtime, and their colors are adjusted with RGB sliders. | Vertex and fragment shaders, manual matrix transforms, per-material instancing, mouse picking with raycasts, Unity UI scripting |
| **MP2: Multi-Pass Vertex Shaders and Object Space Geometry** | A multi-pass shader that deforms and animates geometry in object space. The shader options are packed into a bit mask and sent to the shader from a C# script. | Multi-pass shaders, object-space vertex displacement, bit-mask flags, global shader parameters, procedural animation |
| **MP3: Exploring Coordinate Spaces with Vanishing Effects** | A five-pass shader that interpolates each vertex toward a vanishing point in object, world, eye, or projection space, which shows how the same transform behaves in different coordinate frames. | Coordinate spaces, homogeneous coordinates and the perspective divide, view and projection matrices, multi-pass rendering, debugging with visual output |
| **MP4: Multi-Light Illumination Infrastructure (Ambient and Diffuse)** | A framework that sends several lights of different types (point, directional, and spot) to a shader and shades objects with ambient and diffuse terms. | Lighting models, light data in shader arrays, per-object material parameters, shader and C# integration |
| **MP5: Blinn-Phong Illumination with Spot Lights and Attenuation** | A complete Blinn-Phong model with normalized specular highlights, spot-light cones, and distance and angular attenuation, with each term switchable at runtime. | Blinn-Phong illumination, light attenuation, smoothstep falloff functions, normal transformation |
| **MP6: Projected Planar Shadows with Stencil Masking and Alpha Blending** | Shadows cast on a plane by projecting the geometry along each light's rays. The stencil buffer limits shadows to the receiving surface, and alpha blending controls their strength. | Planar projection (line-plane intersection), stencil buffer, alpha blending, depth offsets to avoid z-fighting, runtime UI |
| **MP7: Post-Processing with Ground Fog and Torch Volumetrics** | Full-screen effects computed from a per-pixel world-position buffer: a height-based ground fog with optional animation, and a torch effect that blurs and dims the scene outside a focus volume and adds a volumetric glow. | Post-processing, multi-camera rendering, replacement shaders, ray-volume intersection, participating-media models, image-space blur |
| **MP8: Shadow Mapping and Planar Mirror Reflections** | Real-time shadow maps with bias control, soft shadows from percentage closer filtering, and selectable resolution, together with a planar mirror rendered from a reflected camera, all combined with the earlier lighting and post-processing. | Shadow mapping, percentage closer filtering, render textures, stencil masking, camera reflection, compositing shaders, reflection-based runtime UI |
| **MP9: Tessellation Shaders with Bezier Surfaces and Height-Map Displacement** | A plane reshaped by blended cubic Bezier profiles along two axes and then displaced by a height map. The mesh is subdivided on the GPU with screen-space or object-space adaptive tessellation. | Hull, domain, and geometry shaders, parametric curves, finite-difference normals, tangent-space normal reconstruction, adaptive level of detail |

# Skills Demonstrated
- **GPU programming:** Vertex, fragment, hull, domain, and geometry shaders written in HLSL, including multi-pass shaders, stencil operations, and replacement shaders.
- **Graphics mathematics:** Matrix transform chains, coordinate-space conversion, homogeneous coordinates, ray and plane intersection, parametric curves, and numerical normal estimation.
- **Illumination and shading:** Ambient, diffuse, and specular lighting for point, directional, and spot lights, with distance and angular attenuation.
- **Shadows and reflections:** Planar projected shadows, shadow maps with filtering and bias, and mirror reflection with a second camera.
- **Image-space techniques:** Render-to-texture pipelines, world-position buffers, volumetric fog models, and blur filters.
- **Geometry processing:** Adaptive tessellation, Bezier surface deformation, and texture-based displacement mapping.
- **Software engineering:** C# and shader integration in Unity, per-material and global parameter management, bit-mask configuration, and reflection-based runtime control panels.

# Code Release Restrictions
Because this is a University of Washington Bothell course, I cannot publicly release my code solutions to these problems. However, code samples may be sent by request for hiring purposes (e.g. reviewing my previous work as it relates to a software engineering job).
