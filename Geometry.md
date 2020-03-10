In computers, everything must be discretized. In geometry processing, shapes are usually represented as triangle sets with which game developers have traditionally modelled their surfaces. The triangle is the simplest type of polygon made of vertexes, that is, a point in three-dimensional space. In geometry, a vertex is a point where two or more curves, lines, or edges meet and it contains information such as color, normal vector and texture coordinates. Two vertices connected by a straight line become an edge. Three vertices, connected to each other by three edges, define a triangle, which is the simplest polygon in Euclidean space. Each of the polygons making up an element is called a face. For rendering, it is usually transmitted a list of faces to the GPU as a set of indices to vertices, and the vertices are sent as position/color/normal structures. This has the benefit that changes in shape, but not in geometry, can be dynamically updated by simply resending the vertex data without updating the face connectivity.

Virtually all commercial graphics-acceleration hardware are designed around triangle rasterization. Starting with the earliest 3D graphics accelerators for the PC, rendering hardware has been designed almost exclusively around triangle rasterization. Many graphics software packages and hardware devices can operate more efficiently on triangles that are grouped into meshes because computer graphics do operations on the vertices at the corners of triangles. A triangle mesh is a type of polygon where the triangles are defined as triples of vertices and ordered in a consistent manner to determine which side of the triangle is facing from a display perspective. The triangle information is usually stored as a collection of triples of indices into the vertex array. 

There are various methods for storing meshes in memory. With the OpenGL and DirectX APIs there are two primary ways of passing a triangle mesh to the graphics hardware, that is, triangle strips and index arrays.
* Triangle strip. One method of sharing vertex data between triangles is the triangle strip. With strips of triangles, each triangle shares one complete edge with one neighbour and another with the next. Another method is the triangle fan which is a set of connected triangles sharing one central vertex. With these methods, vertices are dealt with efficiency resulting in the need to only process N+2 vertices in order to draw N triangles. Although triangle strips are efficient, the drawback is that it may not be obvious or convenient to translate an arbitrary triangle mesh into strips.
* Index array. With index arrays, a mesh is represented by two separate arrays, one array holding the vertices, and another holding sets of three indices into that array which define a triangle. The graphics system transforms the vertices first, and afterwards renders the triangles following the index order on the transformed data. With this method, any arbitrary set of triangles sharing any arbitrary number of vertices can be stored, manipulated, and directly passed to the graphics API.

Another common method for creating a polygonal mesh is by connecting together various primitives. They are primitive polygonal meshes created by the environment which includes cubes, pyramids, cylinders, 2D primitives, such as spheres, squares, triangles, and disks. Once a polygonal mesh has been constructed further steps must be taken before it is useful for games, animation, etc. The model must be texture-mapped to add colors and texture to the surface. Thus, some meshes might add a skeleton for animation along with weights and centers of gravity for use in physical simulation.

There are many disadvantages in representing an object using polygons. Polygons are incapable of representing accurately curved surfaces, so a large number of them must be used to approximate curves in a visually appealing manner. The use of complex models come at the cost of slower performance. In scanline conversion, each polygon must be converted and displayed, regardless of size, and there are frequently a large number of models on the screen at any given time. Often, programmers must use multiple models at varying levels of detail to represent the same object in order to cut down on the number of polygons being rendered.

The main advantage of polygons is that they are faster than other representations and modern graphics card can show a highly detailed scene at a frame rate of 60 frames per second or higher. On the other side, non-polygonal techniques such as surface modeling are incapable of achieving an interactive frame rate (10 frame/s or higher on modern graphics) with a similar amount of detail than polygonal models. Sprites are another alternative faster than polygons, but every required pose must be created individually, while a single polygonal model can perform any animation if the appropriate motion data is applied.

The simplest way to describe the visual properties of a surface is to specify them at discrete points on the surface. The vertices of a mesh are a convenient place to store surface properties, in which case they are called vertex attributes. They include some or all of the following attributes. 
* Position vector. This is the 3D position of the vertex in the mesh. It is usually specified in a coordinate space local to the object, known as model space.
* Vertex normal. This vector defines the unit surface normal at the position of vertex. It is used in per-vertex dynamic lighting calculations.
* Vertex tangent and bitangent. These two-unit vectors lie perpendicular to one another and to the vertex normal. Together, the three vectors define a set of coordinate axes known as tangent space. This space is used for various per-pixel lighting calculations, such as normal mapping and environment mapping.
* Diffuse color. This four-element vector describes the diffuse color of the surface, expressed in the RGB color space. It typically includes a specification of the opacity or alpha (A) of the surface at the position of the vertex. This color may be calculated offline (static lighting) or at runtime (dynamic lighting).
* Specular color. This quantity describes the color of the specular highlight that should appear when light reflects directly from a shiny surface onto the virtual camera’s imaging plane.
* Texture coordinates. Texture coordinates allow a two-dimensional bitmap to be “shrink wrapped” onto the surface of a mesh in a process known as texture mapping. A texture coordinate (u, v) describes the location of a particular vertex within the two-dimensional normalized coordinate space of the texture. A triangle can be mapped with more than one texture; hence it can have more than one set of texture coordinates.

In the engine, vertex attributes are stored within a class data structure. The layout of such a data structure is known as a vertex format. Different meshes require of different attribute combinations, and therefore, different vertex formats. The following are some of common vertex formats:

```cpp
enum GRAPHIC_ITEM VASemantic
{
    VA_POSITION,
    VA_NORMAL,
    VA_TEXCOORD,
    VA_TANGENT,
    VA_BINORMAL,
    VA_COLOR
};

class GRAPHIC_ITEM VertexFormat
{
public:
    // Construction.
    VertexFormat();

    bool GetAttribute(int i, VASemantic& semantic, DFType& type,
        unsigned int& unit, unsigned int& offset) const;
};
```

Clearly the number of possible permutations of vertex attributes, and hence the number of distinct vertex formats, can grow to be extremely large. It is necessary a special management to reduce the number of vertex formats that an engine has to support. In practical graphics applications, many of the theoretically possible vertex formats are simply not useful, or they cannot be handled by the graphics hardware or the game’s shaders. This fact limits themselves to a subset of the useful/feasible vertex formats in order to keep things more manageable. Some GPUs are capable of extracting a subset of attributes from a vertex data structure, so we can also choose to use a single format for all meshes and let the hardware select the relevant attributes based on the requirements of the shader.