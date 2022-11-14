## [Shaders in Unity3D](https://www.alanzucconi.com/2015/06/10/a-gentle-introduction-to-shaders-in-unity3d/) 
### Rendering Workflow in Unity3D:
![unity3dflow](https://www.alanzucconi.com/wp-content/uploads/2015/06/shader-theory.png)

What is a 3D model?
* A collection of coordinates called vertices connected together making triangles
* Each vertex can hold info like
    * color
    * direction it points (called **normals**)
    * coordinates to map texture onto (called **UV data**)

A Model cannot be rendered without a _material_. Materials are (wrappers?) which contain a shader and the value for its properties. So different materials can share the same shader, feeding it with different data.

## Anatomy of a shader

Unity has two different types of shaders
* [Surface](https://docs.unity3d.com/Manual/SL-SurfaceShaders.html)
* [Fragment and Vertex](https://docs.unity3d.com/Manual/SL-ShaderPrograms.html)
    * fixed function shaders ( now obsolete) 

You can now have multiple [SubShader](https://docs.unity3d.com/Manual/SL-SubShader.html) sections. "They contain the actual instructions for the GPU. Unity3D will try to execute them in order, until it finds one that is compatible with your graphics card."

## The properties

* Equal to `public` fields in C# script
* Materials are _assets_ so changes made while game is running in editor are permanent
