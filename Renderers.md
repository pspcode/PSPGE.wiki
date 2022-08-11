## 🤽 Shaders

![shader](https://user-images.githubusercontent.com/110571905/183503352-df933c6d-6c0f-43ac-9990-09a45fdf567c.png)
> this is a realistic shader, this is one of the capabilities of the shader

- 🥇 **What is Shaders?**       
**Shaders** are simple programs that describe proper treatment of both a vertex and a pixel. Vertex shading describes the attributes **(position, texture coordinates, color, etc.)** of a vertex, while in pixels the treatment **(color, depth, alpha values, etc.)** is described.

With the evolution of graphics processing units, several graphics processing software libraries such as **OpenGL** and **Direct3D** began to support shaders. The first **GPU** with shaders support only pixee shading, but vertex shading was quickly introduced as soon as developers began to know the ability of shaders. The first programmable pixel-shading **graphics** card was the **Nvidia GeForce 3 (NV20)**, released in 2001. [4] 

- 🏷️ **how shaders work?**

- basic shader patterns work as follows:      
> The **CPU** sends instructions (compiled in shading languages) and geometric data to the graphics processing unit **(GPU)**, located on the graphics card.
Within the shading of a vertex, its geometry is transformed.
If geometric shading is on the **GPU** and active, some geometric changes are made in the scene
If tesselaation shading is on the **GPU** and active, the geometry in the scene can be subdivided.
The calculated geometry is then triangulated (subdivided into triangles).
The triangles are then divided into quadruple fragments (2 x 2 primitive fragments)
The quadruple fragments are then modified according to the shading of fragments
The depth test is then done; the fragments that pass through will then be sent to be drawn on the screen and can be mixed into a [Frame Buffer](https://pt.wikipedia.org/wiki/Framebuffer).

the type of shaders used in **PSPGE** is the [GLSL](https://pt.wikipedia.org/wiki/GLSL)

- 🎲 **What is GLSL?**

**GLSL (OpenGL Shading Language)** is a high-level [shading](https://en.wikipedia.org/wiki/Shading) [language](https://pt.wikipedia.org/wiki/Linguagem_de_programação) based on the C programming language. The current **GLSL** specification is version 4.10.


☘️ **how to create shaders in api?**

1. first, start by creating a .glsl file.
```glsl
// File name: default.glsl
#version 330 core
```
2. in the class you extended the **Application** class, go to the render( ) method and follow these steps:
```java
    // create an instance of your shader
    private Shader defaultShader;

    public void render() {
        // initialize shader       // put the path where your shader is
        defaultShader = new Shader(filepath);
        // use the shader
        defaultShader.use();       
// the use() method is triggered through the shader ID.
    }
```
```glsl
// example of shader 
#type vertex
#version 330 core
layout (location=0) in vec3 aPos;
layout (location=1) in vec4 aColor;
layout (location=2) in vec2 aTexCoords;
layout (location=3) in float aTexId;

uniform mat4 uProjection;
uniform mat4 uView;

out vec4 fColor;
out vec2 fTexCoords;
out float fTexId;

void main()
{
    fColor = aColor;
    fTexCoords = aTexCoords;
    fTexId = aTexId;

    gl_Position = uProjection * uView * vec4(aPos, 1.0);
}

#type fragment
#version 330 core

in vec4 fColor;
in vec2 fTexCoords;
in float fTexId;

uniform sampler2D uTextures[8];

out vec4 color;

void main()
{
    if (fTexId > 0) {
        int id = int(fTexId);
        color = fColor * texture(uTextures[id], fTexCoords);
        //color = vec4(fTexCoords, 0, 1);
    } else {
        color = fColor;
    }
}
```

🕋 Final Documentation

our API supports two types in your shader, you can input with **'#type vertex'** or with **'#type fragment'**

## 🏄 Texture

- 🍰 **What is texture?**

As for the **graphic** execution to obtain artificial textures, the following processes can be used: **friction, printing, decal and construction**. The **texture** is divided into several graphic visions, because when we see a different surface from others we can call texture, not only when we see different sketches, but when we see different types of textures. 
The graphic **texture**, is the line and the volume, is also a **visual element** in the arts, which sensitizes a surface becoming any material that leaves marks, for example: pen, pencil, canetinha, crayons, markers and ink. To create it, we use points, lines, repeated shapes, placed at the same distance from each other, or at varying distances, creating patterns, which gives uniformity or irregularity to the **created image**.

**Texture function**
> When used in graphic design, the texture refers to the feeling of sensation, touch, and refresh. Texture is a characteristic component of graphic design that elevates the presence of other visualelements such as patterns, colors, illustrations, content, and more.
[Good tutorial about textures here!](https://www.youtube.com/watch?v=FATUxECqhbg)

- 🎮 **Textures for Sprites**         

![spritemath](https://cdn.discordapp.com/attachments/1001900000726491278/1006305188077904053/1659992230639.png)
   
| System | Sprite Hardware | Introduced | Sprites on Screen | Sprites on Line | Max. texels on line | Texture width | Texture height |
|--|--|--|--|--|--|--|--|
| [Amstrad Plus](https://en.wikipedia.org/wiki/Amstrad_CPC) | | 1990 | 16 | 16 | ? | 16 | 16
| [Atari 2600](https://en.wikipedia.org/wiki/Atari_2600) | [TIA](https://en.wikipedia.org/wiki/Television_Interface_Adapter) | 1977 | 5 | 5 | 19 | 16 | 16
| [Atari 8-bit family](https://en.wikipedia.org/wiki/Atari_8-bit_family) | [GTIA](https://en.wikipedia.org/wiki/CTIA_and_GTIA)/[ANTIC](https://en.wikipedia.org/wiki/ANTIC) | 1979 | 8 | 8 | 40 | 16 | 16
| [Game Boy Advance](https://en.wikipedia.org/wiki/Game_Boy_Advance) | Integrated PPU | 2001 | 128 | 128 | 1910 | 8, 16, 32, 64 | 8, 16, 32, 64
| [Commodore 64](https://en.wikipedia.org/wiki/Commodore_64) | [VIC-II](https://en.wikipedia.org/wiki/MOS_Technology_VIC-II) | 1982 | 8 | 8 | 96, 120 | 16 | 16


