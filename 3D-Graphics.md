Videogame graphics are a variety of computer graphic techniques that have been used to visualize images on some screen surface for entertainment. In computer science, computer graphics studies methods for digitally synthesizing and manipulating visual content. The manipulation of visual and geometric information using computational techniques focuses on the mathematical foundations rather than purely aesthetic issues. Graphic engines are interested in the following computer graphics subfields.
1. Geometry: studies ways to represent and process surfaces in a discrete digital approximation since they are not finite. Polygonal meshes are the most common representation, although point-based representations have become more popular recently.
1. Animation: studies ways to represent and manipulate motion over time. Historically, most work in this field has focused on parametric and data-driven models, but recently, physical simulation has become more popular as computers have become more powerful computationally.
1. Rendering: studies algorithms to generate images from a model. Rendering may simulate light transport to create realistic images or it may create images that have a particular artistic style in non-photorealistic rendering. The two basic operations in realistic rendering are transport (how much light passes from one place to another) and scattering (how surfaces interact with light). 

A virtual environment is graphically represented by a scene which contains objects along with their associated knowledge. The interrelationship between the objects and their various attributes, visual or physical is called a scene graph. A scene graph is a general data structure commonly used by modern computer games, which arranges the logical and spatial representation of a graphical scene and may be viewed as a front end to the renderer, constructed to efficiently feed the renderer. 
Scene graphs are useful for modern games using 3D graphics and increasingly large worlds or levels. In these large worlds, memory requirements are major considerations when designing a scene graph. For this reason, many large scene graph systems use geometry instancing to reduce memory costs and increase speed. In real-time computer graphics, geometry instancing is the practice of rendering multiple copies of the same geometry in a scene at once. Although geometry data is duplicated across all instances, each instance may have other differentiating parameters (such as color, position or rotation) changed in order to reduce the appearance of repetition.
The scene graph is a collection of nodes ordered in hierarchy that represent entities or objects in a tree structure. The interior nodes of the hierarchy are defined by class Node (Graphic/Scene/Hierarchy/Node.h) which derives from Spatial class (Graphic/Scene/Hierarchy/Spatial.h).

```cpp
class GRAPHIC_ITEM Spatial
{
   // Access to the parent object
   Spatial* GetParent();
protected:
   // Support for geometric updates.
   virtual void UpdateWorldData();
   virtual void UpdateWorldBound() = 0;
   void PropagateBoundToRoot();

   Transform mLocalTransform;
   Transform mWorldTransform;

   BoundingSphere mWorldBound;
};
```

The Spatial class is designed to represent the local and world coordinate system spaces of the object and its world bounding volume. The local transform determines how the represented object is positioned and oriented regarding to the coordinate space of its parent, also called relative coordinates. The world transform determines how its represented object is positioned and oriented within the coordinate system of the world, that is, absolute coordinates. The world bounding sphere is used for object culling. The function UpdateWorldData() is an implementation of the virtual function in the Spatial base class and has the responsibility to propagate the geometric update to its children. The function UpdateWorldBound() is an implementation of the pure virtual function in the Spatial base class and computes a bounding volume that contains its world bounding volume and of all its children. Both functions are implemented in the Node class.

In linear algebra, linear transformations can be represented by matrices that allows concatenations in an efficient and natural way to process node operations. The linear transformations in the Spatial class are also called Affine Transformations, that is, n+1 dimensional transformation matrices (or 4x4 dimensional matrices for 3D space) which in our engine are applied to perform translation, rotation and scaling operations. In the Spatial class there are two affine transformations expressed in their own coordinate systems, that is, the local transform which its coordinates are relative to the node and the world transform which its coordinates are relative to the world. The Transform class encapsulates the transformation operations for translation, rotation, and nonuniform scale.

```cpp
class Transform
{
    // The default constructor produces the identity transformation. 
    Transform();

    // Implicit conversion.
    inline operator Matrix4x4<float> const&() const;

private:
    Matrix4x4<float> mMatrix;   // M (general) or R (rotation)
    Vector4<float> mTranslate;  // T
    Vector4<float> mScale;      // S
};
```

Nodes are the most basic objects visible on the screen, to be more exact each object that is in the scene graph can be traced back to the base Node interface. A node can have any number of child nodes but only one parent. Nodes on the same level are considered siblings, a node placed a level above relative to the current node is called parent, and a node placed a level beneath to the current node is called a child:

![scene graph](https://user-images.githubusercontent.com/4594154/76546370-476c6180-6483-11ea-9657-2cca2a182e57.png)

The root scene node is a member variable of the scene manager. When we want any object to be visible in our scene, it needs to either be attached to the root scene node or to any descendent node of the root scene node. The scene graph represents a tree structure with a chain of child relations from the root node to the leaf node. The root scene node is at the top of the scene and the entire scene will be, in some way, attached to the root scene node where each node can also have children. Next, we will show the most important node types implemented in the engine and what they are being used for.
* Camera node. Any three-dimensional scene is assumed to have an active camera from which the scene is rendered using a particular projection technique. Only one instance of the camera can be added to a scene graph.
* Billboard scene node. In computer graphics, billboards are textured rectangles that are transformed in such a way that they always appear parallel to the view plane. The main use of billboards is to replace complex three-dimensional models (e.g. grass, bushes, light sources or particles such as fire or explosions) by two-dimensional images. It is crucial that the billboard is always aligned parallel to the view plane in order to keep up the illusion of a three-dimensional shape although only a two-dimensional image is rendered. 
* Skydome node. This scene node uses a hemisphere with a texture on its inner face centred around the camera's location. When the camera rotates, it renders different parts of the sky creating the illusion of a faraway landscape. 
* Mesh node. A polygon mesh is basically a construction of vertices, faces, and edges that defines the shape of an object. The BaseMesh class is the interface which holds the geometry of an object, in other words, is a collection of mesh buffers which contains vertices, indices and material information required to render an object. The basic mesh implemented in the engine are triangles, rectangles, spheres and boxes and its geometry is automatically generated by the MeshFactory class for simple nodes such RectangleNode, CubeNode, or SphereNode. More complicated meshes are handled by specific loaders. The MeshFileLoader class is responsible of loading different type of meshes which can be either static mesh or animated in order to be used by MeshNode and AnimatedMeshNode respectively. 
* Light node. A light scene node is a dynamic light in the scene which makes the objects to be lit. They can be placed in a scene as point light, spot light or directional light and also be visualized by attaching a billboard texture to its node. A point light has a position in space and radiates light in all directions. A spot light has a position in space, a direction, and a limited cone of influence. A directional light comes from a direction of infinite distance.
* Particle system node. A particle in computer graphics is a small geometric object that is used to collectively represent an effect in nature. These effects can be dust in the sunlight, fire, smoke, rain drops, and so forth. A particle system is made of two to three different constructs, an emitter, a particle, and an optional affector. A particle system's position and motion in 3D space are controlled by an emitter. The emitter acts as the source of the particles, and its location in 3D space determines where they are generated and where they move to. The emitter has attached a set of particle behavior parameters which include the spawning rate (how many particles are generated per unit of time), the particles initial velocity vector (the direction they are emitted upon creation), particle lifetime (the length of time each individual particle exists before disappearing), particle color, and many more. The particle system updates each frame of animation in two different stages, the simulation and the rendering stage.

    During the simulation stage, the number of new particles that must be created is calculated based on spawning rates and the interval between updates, and each of them is spawned in a specific position in 3D space based on the emitter's position and the spawning area specified. Each of the particle's parameters (i.e. velocity, color, etc.) is initialized according to the emitter's parameters. At each update tick, all existing particles are checked to see if they have exceeded their lifetime, in which case they are removed during the simulation. Otherwise, the particles position and other characteristics are advanced based on a physical simulation, which can be as simple as translating and/or rotating their current position. After the update is complete, each particle is rendered, in the form of a textured billboard. 

The engine also provides animations via node animators which can be attached to any node. There are several kinds of animators used for producing simple effects.
* Fly circle. This animator lets a node fly in circle around a center point in a specified radius.
* Fly straight. This animator lets a node fly from one position to another within a specified amount of time.
* Follow spline. This animator lets the node follow a specified path.
* Rotation. It rotates around the specified axis.
* Delete. The scene node will be deleted automatically after a specified time.
* Texture. Switches through a specified array of textures and applies those to the node.
* Follow camera. This animator is attached to the camera node and it always stays on the back of any object.

```cpp
class GRAPHIC_ITEM Node : public Spatial, public eastl::enable_shared_from_this<Node>
{    	
    // Support for geometric updates.
    virtual void UpdateWorldData();
    virtual void UpdateWorldBound();
    int mId;
    NodeType mType;
    eastl::string mName;

    SceneNodeList mChildren;
    SceneNodeAnimatorList mAnimators;
};

bool Node::OnUpdate(Scene *pScene, unsigned int timeMs, unsigned long const elapsedMs)
{
   SceneNodeList::iterator i = mChildren.begin();
   SceneNodeList::iterator end = mChildren.end();
   while (i != end)
   {
      (*i)->OnUpdate(pScene, timeMs, elapsedMs);
      ++i;
   }
   // update spatial data
   Spatial::UpdateWorldData();
   //update bounds
   UpdateWorldBound();
   return true;
}
```

A tree node may have many children but only a single parent. The tree hierarchy is designed to allow that any operation performed on a parent automatically propagates its effect to all of its child nodes. The scene graph is updated by using traversals which consists on starting at the root node of the scene graph, compute the world transform at each level of the tree and recursively move down the scene graph to the child nodes, until a leaf node is reached.
Any change in the local transformation implies that the world transformation and the world bounds of the node subtree need to be recomputed. The world bounds are recalculated using traversals in reverse propagation order, from leaf nodes up to the root.

```cpp
void Spatial::UpdateAbsoluteTransform()
{
   if (mParent)
   {
#if defined(GE_USE_MAT_VEC)
      mWorldTransform = mParent->mWorldTransform * mLocalTransform;
#else
      mWorldTransform = mLocalTransform * mParent->mWorldTransform;
#endif
   }
   else mWorldTransform = mLocalTransform;
}

void Spatial::UpdateWorldData()
{
   // Update world transforms.
   UpdateAbsoluteTransform();
}

void Node::UpdateWorldBound()
{
   mWorldBound.SetCenter(Vector4<float>::Zero());
   mWorldBound.SetRadius(0.f);
   for (unsigned int v = 0; v < GetVisualCount(); v++)
   {
      BoundingSphere worldBound;
      BoundingSphere modelBound = GetVisual(v)->mModelBound;
      modelBound.TransformBy(mWorldTransform, worldBound);
      mWorldBound.GrowToContain(worldBound);
   }
   for (auto& child : mChildren)
      if (child)
         mWorldBound.GrowToContain(child->mWorldBound);
}
```

The spatial hierarchy separates the grouping process from the geometric representation in order to make the engine design flexible enough so it can be added and extended multiple type of nodes with different geometric options. The Visual class represents the geometric and the visual appearance attributes of the object. Specifically, geometric primitives require of vertexes, optional indexing, and a visual effect to properly draw the represented object.
The grouping responsibilities are delegated to the Node class which allows access to the visual properties of its derived classes through the GetVisual() virtual function.

```cpp
class GRAPHIC_ITEM Visual
{
    bool UpdateModelBound();
    bool UpdateModelNormals();
    BoundingSphere mModelBound;
protected:
	eastl::shared_ptr<VertexBuffer> mVBuffer;
	eastl::shared_ptr<IndexBuffer> mIBuffer;
	eastl::shared_ptr<VisualEffect> mEffect;
};
```

As we can see in the code above, the Visual data members are in public scope because there are no immediate side effects from reading or writing them. The function UpdateModelBound() and UpdateModelNormals() should be called whenever the model vertices change. The function UpdateModelBound() computes a model bounding volume from the collection of vertices. The function UpdateModelNormals() recalculates the triangle normals from the model vertices in a specific order determined by the primitive type. Additionally, it contains the model bound which is calculated from the visual geometry data and is used to compute the world bound, as shown in UpdateWorldBound() function.

The world bound is a bounding volume for a set of objects is a closed volume that completely contains the union of the objects. Bounding volumes are an approximation of the region of space that the object occupies and are used to improve the efficiency of geometrical operations by using simple volumes to contain more complex objects. Game programmers use bounding volumes that occupies the node and its children space such spheres, axis-aligned bounding boxes, or a bit more complicated oriented bounding box. Convex hulls are more complicated bounding volume that the benefit of a more accurate representation of the object, but the downside is that is more expensive to compute geometrical operations.

The scene graph management system uses bounding volumes for the purpose of effectively culling objects by calculating an intersection between bounding volume of the object and the camera view frustrum. The region of space that the camera can “see” is known as the view frustrum and is defined by six planes as the picture shows. 

![view frustum](https://user-images.githubusercontent.com/4594154/76547190-aed6e100-6484-11ea-9bbc-cd038e7850e9.png)

In the engine, the Culler class implements the algorithm to determine whether a sphere bounding volume is inside the view frustrum, and decide if the contained object is culled and therefore not added to the rendering list for drawing. The algorithm consists on comparing a frustrum plane normal which points inside the view frustrum with the center of the sphere. It computes the dot product between the plane of the view frustrum and the center of the sphere and compares the returned signed distance. If the distance is larger than the radius of the sphere and has a negative sign, it means that the sphere is on the negative side of a plane and therefore outside the entire frustrum. If the distance is larger than the radius of the sphere and has a positive sign, it means that the sphere is on the positive side of the plane. Otherwise, if the distance is shorter than the radius of the sphere, it means that the sphere is on the plane edge. The geometry query is referred to the WhichSidePlane function which test the geometry against each of the six frustum and it can work for convex bounding volumes other than spheres.

```cpp
bool Culler::IsVisible(BoundingSphere const& sphere)
{
    if (sphere.GetRadius() == 0.0f) return false;

    int index = mPlaneQuantity - 1;
    unsigned int mask = (1u << index);
    for (int i = 0; i < mPlaneQuantity; ++i, --index, mask >>= 1)
    {
        if (mPlaneState & mask)
        {
            int side = sphere.WhichSide(mPlane[index]);

            if (side < 0) return false;
            if (side > 0) mPlaneState &= ~mask;
        }
    }
    return true;
}
```

However, the query isn’t exact since the culling system can send an object to render when is not visible. This happens when the sphere bounds intersect the frustrum edges, as it shows the figure below. Even though culling is inexact, it may be used to improve efficiency in visibility determination in a scene graph since is less expensive than computing intersection test for all the triangles of the object.

![culling](https://user-images.githubusercontent.com/4594154/76547352-efcef580-6484-11ea-8b90-5e044b07b145.png)

At the lowest level, a bounding sphere needs to know its location and its size. The two data members that represent such information are a center point and a radius and are calculated from the vertex information that defines the object. Specifically, the ComputeFromData method constructs the bounding volume from the vertices and calculates the required center and radius of the sphere to update the model bound of the object. At the same time, the model bound is required to calculate the world bound of the node by using two member function of this class. The TransformBy member function transforms a bounding volume in model space to world space. It applies the model-to-world transformation to the bounding sphere and as result, it returns the bounding sphere in world space coordinates. The GrowToContain member computes the bounding volume of a node. This function is propagated up to their parents through the scene graph to compute their containing bounding volumes. The bounding sphere class also provides WhichSide method to support the already explained “which side of plane” query for culling nonvisible objects. 

```cpp
class GRAPHIC_ITEM BoundingSphere
{
public:
    ~BoundingSphere();
    BoundingSphere();
    BoundingSphere(BoundingSphere const& sphere);

    inline void SetCenter(Vector4<float> const& center);
    inline void SetRadius(float radius);
    inline Vector4<float> GetCenter() const;
    inline float GetRadius() const;

    int WhichSide(CullingPlane const& plane) const;
    void GrowToContain(BoundingSphere const& sphere);
    void ComputeFromData(int numVertices, int vertexSize, char const* data);

private:
    // (center, radius) = (c0, c1, c2, r)
    Vector4<float> mTuple;
};
```
