The showcase game dig into the internals of the game architecture and show how to tie the application layer, the game logic, and game views together with the event system. It features most of the game components we have explained so far, such as graphics, physics and AI. Still, other game components need to be completed in the engine, for instance, the networking system which would allow us to create a multiplayer game over the Internet.
The game project is created separately from the engine in order to differentiate the game code from the engine code. In the GameEngineTutorial/Source directory can be found the Quake game project folder which contains all the game-specific C++ code for the entire game. Not only the source code must be clearly separated but also any kind of file asset in the game. In the GameEngineTutorial/Assets directory can be found all the game-related content which includes audio, graphic effect, and XML files for configuration and data-driven actors. 

In the engine, the GameApplication, BaseGameLogic and BaseGameView are the core classes that control the entire game and are used as base for the application, logic and view classes. They manage game-specific code using a common design pattern, the template method pattern. It is a behavioral design pattern that defines the skeleton of the game application superclass, and allow subclasses to override specific virtual functions in order to add game code without changing the base class structure.

In the application layer, the QuakeApp game application which extends the GameApplication class is created and initialized in the main startup function. Since most of the work is done in the GameApplication base class, the purpose of its derived class is to act as a configuration by overriding the following virtual function; The RegisterGameEvents() virtual function allows the game-specific subclass to register all its game events during the game initialization. The pure virtual CreateGame() function responsible for creating the game logic, and the virtual functions responsible for handling game views, such as AddView and RemoveView.  

```cpp
class QuakeApp : public GameApplication
{
public:
   // Abstract base class.
   QuakeApp();
   virtual ~QuakeApp();

   virtual void CreateGame();

   virtual void AddView(const eastl::shared_ptr<BaseGameView>& pView);
   virtual void RemoveView(const eastl::shared_ptr<BaseGameView>& pView);
   virtual void RemoveViews();
   virtual void RemoveView();

protected:
    virtual void RegisterGameEvents(void);
    virtual void CreateNetworkEventForwarder(void);
    virtual void DestroyNetworkEventForwarder(void);
};
```

The logic layer is where the gameplay takes place, that is, the specific way in which players interact with a game through the game rules. The gameplay system is defined in the QuakeLogic class which derives from GameLogic and handles all the different the game states in which it can be in with two functions: OnUpdate() and ChangeState(). 

The game logic OnUpdate() vritual function begins by updating the lifetime of the object. It works as a state machine consisting on a switch statement which processes the current game state and manage the transitions to other states. This function also performs any per-frame operations such as, updating all the game objects, the process manager and the physics system.

The ChangeState() virtual function is called whenever we need to transit to a new state. Most of this state processing happens in the base GameLogic, and the QuakeLogic needs to override this function in order to implement game-specific state processing. The base GameLogic is only interested on detecting when the game begins so it can wait for players to connect, and the QuakeLogic overrides this function for handling game-specific actors creation and spawn. 

```cpp
class BaseGameLogic
{
public:
   virtual eastl::weak_ptr<Actor> GetActor(const ActorId id) = 0;
   virtual eastl::shared_ptr<Actor> CreateActor(
      const eastl::string &actorResource, 
      tinyxml2::XMLElement *overrides, 
      const Transform *initialTransform = NULL,
      const ActorId serversActorId = INVALID_ACTOR_ID) = 0;
   virtual void DestroyActor(const ActorId actorId) = 0;
   virtual bool LoadGame(const char* levelResource) = 0;
   virtual void SetProxy() = 0;
   virtual void OnUpdate(float time, float elapsedTime) = 0;
   virtual void ChangeState(enum BaseGameState newState) = 0;
   virtual void SyncActor(const ActorId id, Transform const &transform) = 0;
};
```

All the different game states are represented by the BaseGameState enumerator. Initially, the game is presented in the main menu BGS_MAINMENU in which the game-specific state will add a human view for the menu interface. The menu has two main options: create a new game with the selected options or join a game by filling out the host editbox (the second option is still not implemented). After clicking on the Start button, it is sent the event that request to start a new game, making the game to wait for the players to connect in the BGS_WAITINGFORPLAYERS state. The first thing that game-specific ChangeState() does is to call the base class since there may be important processing to do. Specifically, in this state the base class removes the front game view, which is assumed to be the main menu and reads the options from the application layer to find out how many players are expected. With this information the game-specific class will be able to add all the expected views for any type of player (human players, AI players or remote players) to the list of views that the game application maintains. Once it is confirmed that all the players are ready, the game will change to the loading game environment state BGS_LOADINGGAMEENVIRONMENT. If it is a network game, the host tells each attached client which XML file level to load. All loading happens from the local machine, in which the base game logic will load the XML file level as static actor, and will call the game-specific delegate function to load any actors which play a role in the game level. Each client remains idle in the state BGS_WAITINGFORPLAYERSTOLOADENVIRONMENT until all human players report that their environments are loaded. After changing to the BGS_SPAWNINGPLAYERACTORS state, the game will spawn all the players into their level, it will attach them to their related type of view, and it will send the new actor event to let other systems know that an actor has been created. 

The view layer is responsible for presenting the game, accept input, and translate that input into commands for the game logic. We have seen that the QuakeApplication can attach three different type of views: a view for a local human player, a view for an AI player, and a view that represents a player on a remote machine.
The view for the human player uses the graphic system to render the scene as well as the user interface, and the audio system for displaying sounds. There are two classes which inherit from the human view, QuakeMainMenuView that defines the main menu view for the game, and QuakeHumanView that defines the main game view. They need to override the same functions but obviously perform different tasks.

```cpp
class QuakeHumanView : public HumanView
{
public:
   virtual bool OnMsgProc( const Event& event );	
   virtual void RenderText();	
   virtual void OnUpdate(unsigned int timeMs, unsigned long deltaMs);
   virtual void OnAttach(GameViewId vid, ActorId aid);

   virtual void SetControlledActor(ActorId actorId);
   virtual bool LoadGameDelegate(tinyxml2::XMLElement* pLevelData) override;

protected:
   eastl::shared_ptr<QuakePlayerController> mGamePlayerController;
   eastl::shared_ptr<QuakeCameraController> mGameCameraController;

   eastl::shared_ptr<QuakeStandardHUD> mGameStandardHUD;
   eastl::shared_ptr<Node> mPlayer;
};
```

The QuakeHumanView relies on the HumanView class to keep track of the audio through the process manager, display and update a list of visual screen elements such as the user interface on top of the scene, forward the input events to the attached screen elements, and if the input event is not consumed by any screen element then it will be passed to a corresponding device handler. The QuakeHumanView class hooks into the event handler from the application layer for user interface processing or input device handling. It has a reference to a QuakeStandardHUD object for UI rendering and two references to controller objects which allows the human player to interact with the game. The QuakeCameraController class implements a free-fly camera node and the QuakePlayerController class represents the currently controlled player node. Both of them are updated each frame but only one of them can be active to receive input message. It is a common practice to factor control systems that have a particular interface, like keyboard controls, into a class that can be attached and detached as necessary. Both controller classes wire in to the base HumanView class and respond to its events by implementing the BaseMouseHandler and BaseKeyboardHandler interfaces. Keyboard and mouse events are recorded as they happen and are processed in the HumanView OnUpdate() function to translate these interface events into gameplay events, for example pressing the left mouse button could trigger the fire weapon event.

So far, we have introduced the three main layers in a generic manner which could be applied to any kind of game. At this point, we will proceed to describe the game in detail, explaining every single implemented feature. But before getting into specific aspects of Quake, it is important to have an overall understanding of the game engine system which we have provided through the documentation.

## Quake Game

The game is a third-person shooter simplified version of the Quake III Arena which has been developed for educational purpose. In this game, a player moves around a real-time 3D virtual world with a familiar mixture of gothic and technological architecture viewed from a third-person perspective. The game mode consists on a duel against an AI agent which has equal strength and abilities than the player avatar and the main goal is to score points by killing or fragging the opponent. This can be accomplished by shooting the enemy using the available weapons while navigating and collecting items such as ammunitions, healths, armors, weapons and powerups throughout the map which are meant to aid during the combat. A typical duel match gameplay requires of map knowledge to read opponents and figure out when to pressure, keep distance or retreat altogether while timing the needed items to control the map. 
After a player has been fragged, that is the player’s health points has reached zero, the game can continue by respawning the player in a new position with health points restored, but without any weapons or power-ups previously gathered.

The player needs weapons to defend himself or to attack an enemy, and they can be picked up at different locations in the level. It is important to understand the strength and weakness of each weapon, and knowing in which circumstance to use them is what it makes the difference on the player performance.

* Rocket Launcher. It is one of the most lethal weapons in the game. It fires rockets that inflict around 100 points of damage on impact. When the rocket explodes near a player it will still inflict splash damage. Despite of its power and effectiveness, its ammo is limited and the rocket can harm the player who fired it as well.

    ![Rocket Launcher](https://user-images.githubusercontent.com/4594154/76410675-40acf400-6388-11ea-9c7a-0f41daf1839f.png)

* Machine Gun. It is the most effective default weapon. Its automatic fire inflicts between 5 and 7 points of damage per bullet. The machine gun has a quite high rate of fire and is pretty accurate at long-range distance. It is usually used to preserve the ammo of the other weapons so that anyone can kill a weaker enemy without wasting valuable ammo.

    ![Machine Gun](https://user-images.githubusercontent.com/4594154/76410808-7f42ae80-6388-11ea-9cee-f3a49e211d5c.png)

* Gauntlet. It is a circular-saw melee weapon with a spinning blade that can be accessed by default. The weapon doesn’t require any ammunition and is meant for close combat. It can inflict 50 points of damage when successful hit a close enemy and can usually kill opponents in less than 3 strikes.

    ![Gaunlet](https://user-images.githubusercontent.com/4594154/76416433-fed57b00-6392-11ea-994b-3d722fb889a2.png)

* Grenade Launcher. It fires grenades that bounce around for about three seconds before they explode. Each grenade can inflict up to 100 points of damage, thus inflict splash damage when the enemy is within range. The Grenade Launcher is more of a utility for close range area denial. Littering the floor with grenades on a retreat can be very helpful when trying to escape from an enemy, and is lethal in a closed-combat situation.

    ![Grenade Launcher](https://user-images.githubusercontent.com/4594154/76418561-be77fc00-6396-11ea-9deb-fcab1aa5ec01.png)

* Lightning Gun. It fires a powerful stream of lightning at a target that inflicts about 80 points of damage for each second a player is hit by the beam. The beam eats up ammo very fast, and is limited in range so distant enemies can get away unharmed. This highly precise weapon is very popular due to its attack rate that can quickly deplete an enemy’s health. 

    ![Lightning Gun](https://user-images.githubusercontent.com/4594154/76418662-e9625000-6396-11ea-9508-7d9d51c3d5b2.png)

* Plasma Gun. It fires slow bursts of blue iron plasma. Each plasma inflicts approximately 20 points of damage, and the impact can generate a very small amount of splash damage. Despite of being a difficult weapon to handle, it can become very effective at close distance since it is very hard for the enemies to avoid a burst of plasma pulses.

    ![Plasma Gun](https://user-images.githubusercontent.com/4594154/76418720-09920f00-6397-11ea-80b8-6b38030bb79f.png)

* Railgun. It is the most powerful instant hit weapon. A slug that inflicts 100 points of damage on a direct hit is ejected at an extremely high speed, however the rate of fire is rather low. The railgun is very accurate even over large distances and is a popular weapon that fires a slug in a straight line like a sniper rifle.

    ![Railgun](https://user-images.githubusercontent.com/4594154/76418771-20d0fc80-6397-11ea-851f-cc50c968dcb5.png)

* Shotgun. It is a very lethal weapon at close range. Though the weapon appears double-barreled, it only uses one shell of ammunition per discharge with a spread of 11 pellets. Each pellet inflicts approximately 10 points of damage. The pellets disperse in a spread pattern, which makes the weapon less effective at anything above mid-range, but at point-blank can frag an enemy instantly.

    ![Shotgun](https://user-images.githubusercontent.com/4594154/76418822-39411700-6397-11ea-84d3-b67072bf1143.png)

    ![Weapon Stats](https://user-images.githubusercontent.com/4594154/76419013-8de49200-6397-11ea-8936-f12337d81a1d.png)

There are different types of items along the map such as armor, ammo, and health that the player will need for surviving or increasing the advantage. When the player picks any item from the environment, the item will disappear for a certain amount of time and the player’s internal status will change depending on the picked item.

* The Red Armor gives a player 100 armor points when picked up, with a maximum of 200. It absorbs 2/3 of an attack, it can be stacked with Yellow Armor, and the spawn timer is 25 seconds by default.

    ![Red Armor](https://user-images.githubusercontent.com/4594154/76419095-b4a2c880-6397-11ea-8170-1784b49ca91c.png)

* The Yellow Armor grants a player 50 armor points when picked up, with a maximum of 200. It absorbs 2/3 of an attack, it can be stacked with Red Armor and the spawn timer is 25 seconds by default.

    ![Yellow Armor](https://user-images.githubusercontent.com/4594154/76419178-d4d28780-6397-11ea-9ad4-cea68b917789.png)

* The Armor Shard Armor grants the player 5 Armor points. Armor Shards are best used to repair damaged Armor; especially powerful armor such as Red Armor.

    ![Green Armor](https://user-images.githubusercontent.com/4594154/76419282-fa5f9100-6397-11ea-89e1-f0ab2379cb9b.png)

* The Megahealth. It is a powerup that grants the user 100 health up to max health points of 200. Its default spawn timer is 35 seconds.

    ![Mega Health](https://user-images.githubusercontent.com/4594154/76419441-401c5980-6398-11ea-8029-19a22ffa88d9.png)

* 50 health. This item adds 50 to the player’s heath. This item can only be picked up when the player’s health is below 100.

    ![Large Health](https://user-images.githubusercontent.com/4594154/76419542-6b06ad80-6398-11ea-8aa5-4497840dee15.png)

* 25 health. This item adds 25 to the player’s heath. This item can only be picked up when the player’s health is below 100.

    ![Normal Health](https://user-images.githubusercontent.com/4594154/76419618-8a9dd600-6398-11ea-9202-275fa4958ac6.png)

* 5 health. The player can pick up as many of these health items as can be found. Each green health will add 5 to the player’s health.

    ![Low Health](https://user-images.githubusercontent.com/4594154/76419774-d781ac80-6398-11ea-9d1e-77134b6a1bff.png)

* Ammo

    ![Ammo Stats](https://user-images.githubusercontent.com/4594154/76419931-2596b000-6399-11ea-9390-8ded5dc9951d.png)

There are structural elements which don’t have any effect on the player status but are used to access different areas of the map.

* Teleporter. These portals will teleport you all over the map. Handy for getting to certain spots in the map quickly.

    ![teleporter](https://user-images.githubusercontent.com/4594154/76420301-d1400000-6399-11ea-9426-705e2e56abcd.png)

* Jump Pads. When the avatar run onto one of these pads, it will be quickly launched upward in order to reach higher parts of the level. 

    ![jumppad](https://user-images.githubusercontent.com/4594154/76420395-f3d21900-6399-11ea-8249-4c2fadc62fcc.png)

At the moment, there is only one map available called Blood Run which consists on three main areas connected primarily by a long, T-shaped corridor on the lower level. There is a high degree of connectivity in this level with two teleporters and two jump pads that connect different areas and allows the combat to take place across the full breadth of the map.

The central vault is the most valued and iconic location on the map. Most notable for a precarious jump from the upper level to the Red Armor alcove, the player risks falling to the lower level or becoming pinned down on the armor shelf. The Shotgun can be found below the high pillar area at the top of the widespread stairway. A teleport, 50 Health and some ammunition around the corner in the lower level which connects directly to the upper level. At the base of the Vault spawn the Railgun and some minor 5-Armors.

![bloodrun1](https://user-images.githubusercontent.com/4594154/76420534-2bd95c00-639a-11ea-851b-368ad32cf6f6.png)

The narrow passageway through the main Hall has the Mega Health sitting in the center and some ammunition along the way. One end of the hall has the Lightning Gun and a bounce pad that escapes towards the upper level, while the other leads you to the base of the Rocket Launcher area.

![bloodrun2](https://user-images.githubusercontent.com/4594154/76420647-59bea080-639a-11ea-9fca-b507e6f957e7.png)

The area to the right exiting the main room contains a Rocket Launcher on the upper level. The room also contains a Yellow Armor on the lower level, two staircases, a teleporter that lead back to the central Vault, and few 5 Healths lined up. The area has a tactical importance for trapping the enemies off guard as they gear up and try to secure the important weapon. 

![bloodrun3](https://user-images.githubusercontent.com/4594154/76420754-85418b00-639a-11ea-84a1-1dee033a5ed7.png)

The 3-way room is located behind the center area, right across the long bounce pad. This final room is a small and tight space perfect for catching the enemy off guard since it has three different exits; two take the player quickly to the Vault, while the third drops the player down into the Mega Health Hall. The Plasma Gun and Armor Shards are placed in the near middle of the room.

![bloodrun4](https://user-images.githubusercontent.com/4594154/76420831-a4d8b380-639a-11ea-8517-7ffd91e2e2fa.png)

## Quake Implementation

Quake III Arena was developed by id Software with the id Tech 3 engine. Unlike most other games released at the time, Quake III Arena requires an OpenGL-compliant graphics accelerator to run. The graphic technology of the game is based tightly around a "shader" system where the appearance of many surfaces can be defined in text files referred to as "shader scripts." Quake 3 introduced spline-based curved surfaces in addition to planar volumes, which are responsible for many of the surfaces present within the game. Quake 3 also provided support for models animated using vertex animation with attachment tags (known as the .md3 format), allowing models to maintain separate torso and leg animations while holding weapons. Other visual features include volumetric fog, mirrors, portals, decals, and wave-form vertex distortion.

In our engine, we use the assimp library to load and process geometry of Quake 3 data formats, that is, the bsp maps and the md3 models. However, there are missing features from the id Tech 3 engine since the library doesn’t read the Quake file shaders, it doesn’t include spline-based curved surfaces and the models neither attach to any weapon nor load animations. In order to overcome these limitations, we have added some modifications in the assimp library using part of the Irrlicht graphics engine code which supports Quake3 shaders and Bezier patches for curved surfaces. Although assimp is not intended to display Quake shader effects, we have added part of Irrlicht code for loading any texture in the shader files. As result, it is replaced the shader effect for a texture with some transparency which our engine loads and apply onto the surfaces. 

Regarding to the Quake 3 animated models, the assimp library has implemented an attachment system which decompose a model in multiple parts without any animation data. In addition to the torso, leg and head, we have added attachment to a weapon and also animation data associated to each part of the model. The source code of the changes is available for anyone interested.

When the game starts up, it is loaded an XML level file which contains the map and its actors. The Quake file level is in GameEngineTutorial/Assets/World directory and it defines all of the static actors that the base game logic is responsible to load, that is, the game map and the skybox.

```xml
<World name="Bloodrun" >
	<StaticActors>
		<Actor resource="actors\quake\maps\bloodrun.xml" />
		<Actor resource="actors\quake\skies\afternoon_sky.xml" />
	</StaticActors>
</World>
```

All the actor files contain actor components, particularly, the game map actor components are the physics component which load the bsp map file for collision detection, and the render component for drawing the static mesh level. 
From the bsp tree, we read two type of geometry for collision detection; The leaf nodes contain primitive shapes called brushes which are restricted to convex shapes just to reduce the complexity of geometry processing. The other type are the curved surfaces which are created as concave shapes using the Bezier algorithm. It is worth noting, that while debugging physics the collision detection is very fast when processing convex shapes. However, there is a delay while processing certain areas with concave shapes that we can only solve by running the game on release mode.

We have stated that the assimp library is responsible for loading Quake 3 levels. They are stored in pk3 files which is a compressed file for storing multiple assets such images, textures, and geometry information that belongs to the level. The MeshFileLoader located in Graphic/Scene/Element/Mesh will create the mesh buffers filled out with the required rendering data for the MeshNode to draw the whole static level. When rendering large meshes such as static environment, it is common to use visibility algorithms to determine which surfaces need to be rendered, so we can optimize the number of vertices and associated data that will be sent to the rendering system. Currently we haven’t implemented any visibility system in the engine, but it is possible to render the scene entirely at an optimal frame rate by using a Texture2Array shader effect which is an array for 2D textures with the same size and format. From the shader side, they are treated as a single resource, and sampling them requires of an extra coordinate that indicates which array element to sample from. Any Quake environment could contain over 20 different texture sizes which can be classified in diffuse with/without transparency. We use the texture size as the extra coordinate required for sampling the texture array and at each level, we create and fill out visual data with mesh buffer vertices, indices and texture. Nowadays graphics cards have enough memory space that can afford to render completely Quake levels using this technique in which we create visual data based on the different texture sizes.

```xml
<Actor type="Map" resource="actors\quake\maps\bloodrun.xml">
   <TransformComponent>
	<Position x="0" y="0" z="0"/>
	<YawPitchRoll x="0" y="0" z="0"/>
   </TransformComponent>
   <PhysicsComponent>
        <Shape>BSP</Shape>
        <Density>Infinite</Density>
        <PhysicsMaterial>Normal</PhysicsMaterial>
        <Mesh>art\quake\maps\bloodrun.bsp</Mesh>
   </PhysicsComponent>
   <MeshRenderComponent>
	<Mesh>art\quake\maps\bloodrun.pk3</Mesh>
	<Material type="0" />
   </MeshRenderComponent>
</Actor>
```

There are four different type of actor components in Quake, BaseFire, BasePickup, BaseTarget and BaseTrigger which define a specific behavior shared among actors of the same type. In the Assets/Actors/Quake folder can be found all the different actors such as, firing and explosion weapon effects, item models which can be picked up, target actors which define spawn positions in the world, trigger actors which are structure elements that let the players access other areas, and the player actors which are represented in any possible view, human controlled, AI or remote.
The BaseFire is the base actor component class for projectiles created after firing weapons such as RocketLauncher, GrenadeLauncher or Plasmagun. The BasePickup, BaseTarget and BaseTrigger are the base actor component classes needed for creating all the different actors that belong to a level map in the game-specific load function.  This function takes place after parsing the bsp level file, and will spawn all the actors for duel gameplays.

```xml
<Actor type="Fire" resource="actors\quake\effects\rocketlauncherfire.xml">
   <TransformComponent>
	<Position x="0" y="0" z="0"/>
	<Scale x="1.0" y="1.0" z="1.0" />
	<YawPitchRoll x="0" y="0" z="0"/>
   </TransformComponent>
   <PhysicsComponent>
        <Shape>Box</Shape>
        <Density>heavy</Density>
        <PhysicsMaterial>Normal</PhysicsMaterial>
        <RigidBodyTransform>
		<Position x="4" y="0" z="0"/>
		<YawPitchRoll x="0" y="0" z="0"/>
		<Scale x="6" y="2" z="2" />  
	</RigidBodyTransform>
   </PhysicsComponent>
   <MeshRenderComponent>
	<Mesh>art/quake/models/ammo/rocket/rocket.md3</Mesh>
	<Material type="1" />
   </MeshRenderComponent>
   <RocketFire>
	<Projectile type="4" code="2" explosion="10000" />
   </RocketFire>
</Actor>
```

The RocketFire class derives from the BaseFire class and represents the firing rocket. This actor component class updates the projectile timing and creates the explosion actor after the internal timing is up. Additionally, it is necessary three more actor components to properly create a firing rocket; The transform component provides the necessary properties to translate, rotate and scale the rocket. The physics component encapsulates the rocket in a colliding box shape with the properties required to freely fly toward the aimed trajectory. The rigid body transform allows us to offset the rocket position, rotation and scale, in order to place it slightly ahead of the rocket launcher muzzle. As we know, the physics system informs to the other system about the changes in the rigid body transform after the simulation, which means that we only need to worry about putting the physics transformation data and let the other systems update from it. The mesh renderer component will load the md3 model with transparent material as the parameters states and it will use the MeshFileLoader to create an AnimatedMeshNode. We have learnt that this node is responsible for drawing animated mesh, skeletal animation and morph target animation, but in this case, it will also draw the md3 model without any animation associated.

```xml
<Actor type="Weapon" resource="actors\quake\models\weapon\shotgun.xml">
   <TransformComponent>
	<Position x="0" y="0" z="0"/>
	<YawPitchRoll x="0" y="0" z="0"/>
   </TransformComponent>
   <AudioComponent>
	<Sound>audio/quake/sound/misc/w_pkup.wav</Sound>
	<Looping>0</Looping>
   </AudioComponent>	
   <PhysicsComponent>
        <Shape>Trigger</Shape>
        <Density>Infinite</Density>
        <PhysicsMaterial>Normal</PhysicsMaterial>
        <RigidBodyTransform>
		<Position x="0" y="0" z="0"/>
		<YawPitchRoll x="0" y="0" z="0"/>
		<Scale x="16" y="16" z="16" />  
	</RigidBodyTransform>
   </PhysicsComponent>
   <MeshRenderComponent>
	<Mesh>art/quake/models/weapons2/shotgun/shotgun.md3</Mesh>
        <Material type="0" />
	<Animator> <Animation type="18" /> </Animator>
   </MeshRenderComponent>
   <WeaponPickup>
	<Weapon type="0" code="1" wait="40000" ammo="10" />
    </WeaponPickup>
</Actor>
```

The WeaponPickup actor component derives from the BasePickup class and represents the weapon that the player has already picked up in the level. This class along with the other BasePickup derived classes handles the respawn timing of the associated item actor by setting the scene node visibility to true or false depending whether the weapon has respawned or not. Although all the actors which can be picked up represent different kind of items, they contain the same actor components behaving the same way. The audio component contains the audio file which is loaded by the resource manager when the actor is created and will be played whenever the player picks up any weapon item. The physics component creates a ghost trigger which is a box volume defined by the scale parameter of the rigid body with no collision response. Ghost triggers are used to detect which objects entry and exit the containing area. The physics system will inform to the game logic of any object entering or leaving the area so it can decide whether the weapon can be grabbed or not. The mesh renderer component will create an AnimatedMeshNode from the md3 model which is loaded without transparency and will attach a simple rotation animator to the already created node. It is important to distinguish the animated meshes created for skeletal animation or morph target animation from the animators which are attached to the scene node for creating simple animation effects.

```xml
<Actor type="Explosion" resource="actors\quake\effects\bulletexplosion.xml">
   <TransformComponent>
	<Position x="0" y="0" z="0"/>
	<Scale x="1.0" y="1.0" z="1.0" />
	<YawPitchRoll x="0" y="0" z="0"/>
   </TransformComponent>
   <BillboardRenderComponent>
	<Material type="1" />
	<Animator type="96" time="600" />
	<Texture>
		art/quake/models/weaphits/bullet1.jpg,
		art/quake/models/weaphits/bullet2.jpg,
		art/quake/models/weaphits/bullet3.jpg,
		art/quake/gfx/colors/black.jpg
	</Texture>
	<TextureColor r="1.0" g="1.0" b="1.0" a="1.0" />
	<TextureSize x="16.0" y="16.0" />
   </BillboardRenderComponent>
</Actor>
```

The explosion actor is only created to display a graphic effect. The render component creates a billboard node to which it is attached a texture animator and shows a short explosion animation after the projectile has impacted. It can be marks left of the machinegun bullets, spreading pellets of the shotgun, plasma pulses, and grenades or rocket explosions. Similarly, if any player has been hit by a direct impact weapon then it is created an effect which contains short bleeding animation attached to a billboard scene node.

```xml
<Actor type="Player" resource="actors\quake\players\player.xml">
   <TransformComponent>
	<Position x="0" y="0" z="30"/>
	<YawPitchRoll x="0" y="0" z="0"/>
   </TransformComponent>
   <PhysicsComponent>
	<Shape>Controller</Shape>
	<Density>glass</Density>
	<PhysicsMaterial>Normal</PhysicsMaterial>
	<RigidBodyTransform>
		<Position x="0" y="0" z="6"/>
		<YawPitchRoll x="0" y="0" z="90"/>
		<Scale x="24" y="24" z="60" />  
	</RigidBodyTransform>
   </PhysicsComponent>
   <MeshRenderComponent>
	<Mesh>art\quake\models\players\player\lower.md3</Mesh>
	<Material type="0" />
   </MeshRenderComponent>
</Actor>
```

As simple as the player XML file may looks, it is by far the most complicated actor implemented. In the game-specific code, it has been created a PlayerActor derived from the main Actor class which defines a character (NPC or human) in the Quake world. The implementation has been ported from the released Quake 3 Arena source code and its entire purpose is to manage characters data such as player states, actions and animations.

The physics component creates a kinematic character controller which the physics simulation automatically computes for dynamic movement. The character is modeled using an upright capsule shape which has the advantage that the lower spherical cap smooths up/down movement when it moves over small obstacles or over stairs. We only need to define their main parameters such as the gravity or the falling speed, the collision flags, and the step-up operation in which the current capsule position changes by a step height amount. During the game we can modify the walk and jump direction and the physics simulation will take care of the movement on the surface for sliding if it is inclined, falling down if there is no contact with the ground, pushing objects by applying impulse to the object or stopping if it hits a wall.

The renderer component will load the md3 model through the MeshFileLoader class. The difference with the other actor’s renderer component is that we are loading an animated md3 model composed by multiple parts of the model, the upper part contains the head, the torso and the weapon, and the lower part is associated to the leg. 
In the mesh parameter, it is only stated the file of model’s lower part but that is enough because the library will associate that part with the rest of the body in the same directory where the md3 file is loaded. Regardless what type of player we are loading, the naming must be respected since the library will look specifically at the predefined names.
Each part of the player model has associated animation parameters used for the AnimatedMeshNode to render the mesh vertices depending on the current animation (see AnimationType enumerator in the PlayerActor class), and the current animation frame calculated based on the frames per second parameter.

```cpp
    AnimationData md3Animation;
    md3Animation.mBeginFrame = atoi(start.C_Str());
    md3Animation.mEndFrame = atoi(end.C_Str());
    md3Animation.mLoopFrame = atoi(loop.C_Str());
    md3Animation.mFramesPerSecond = (float)atoi(fps.C_Str());
    md3Animation.mAnimationType = atoi(type.C_Str());
    meshMD3->AddAnimation(md3Animation);
```

Upon any actor creation there is always an ongoing game event, for example, the environment is being loaded or the physics system sends a collision event. The game-specific events defined in QuakeEvents are the main communication between game logic/view and we have included the necessaries for the Quake 3 Arena code to run into our engine. The SpawnActor, MoveActor, FallActor and JumpActor events are sent by the PlayerActor to communicate a change on the player position. The game logic receives these events so it can apply an action on the physics depending on the nature of the event, and if certain conditions have met, it also sends a sound event. Whereas the game view receives these events to update the animation mesh state.

It may seem that we are overcomplicating the implementation when we are sending a sound event while dealing with the current action event. Be aware that by doing so, we are letting the system to handle the events separately, instead of generating additional code that would couple the HumanView Audio with the Game Logic. The advantages of working this way is better appreciated when we are developing more complicated games that would require of nested and mixed code from different game system to implement specific mechanics. Such line of development makes the game harder to understand, especially when debugging for fixing any issue, which our game engine would solve by triggering chained events and, therefore, delegating the specific implementations to the responsible subsystems.

The FireWeapon and ChangeWeapon events are also sent by the PlayerActor in the UpdateWeapon method. The process of changing the weapon happens in two phases when the player is not firing. In the lowering phase, the player drops the current weapon and send an event to the human view so it can start the weapon lowering animation. In the raising phase, it is sent an event to the human view to start the new weapon raising animation.

Before any weapon fires, it is checked that the player is not changing the weapon and that there is enough ammo to send the firing event to the game logic/view. From the game logic side, all the weapons calculate the weapon muzzle position and orientation from which the projectile will exit, and then call a firing function for the current active weapon. Although every weapon has a unique way to handle the firing action in separated functions, they all follow the same steps. The gauntlet, shotgun, machinegun, railgun and lightning gun are direct impact weapons with different attack range, aiming accuracy and amount of damage. They need to calculate the necessary physics ray collisions within the attack range of the weapon, and some of them add imprecision, specifically the machinegun bullets and shotgun pellets. If there is any hit towards the aiming direction of the weapon, then we create the bleeding actor effect close to the hit point, reduce the target player status after calculating the generated damage, and emit the proper pain sound event. In case that the calculated damage makes the player health status reach zero, the dead actor event is sent to let the human view update the animation.

The weapons that create projectile actors need to calculate the direction of the muzzle and the required force to fire a projectile. Afterward the physics system will handle the projectile simulation in the environment and report to the game logic any collision detected with the surface or other players. The rocket and plasma projectiles explode upon any contact or when their inner explosion time is up, and the grenade projectile only when the time is up. At this point the derived BaseFire actor component will create an explosion actor and a splash damage event is sent to the game logic. The splash damage calculates the distance between the player and the explosion position, and if it is within the damage range of the weapon then it proceeds to calculate the damage following exactly the same steps as direct impact weapons.

We can see that there are many game assets which are involved in the construction of actors, such as models, textures and sounds. It wouldn’t be reasonable to load all of them when the player is carrying out an action since that would slow down the performance, neither we want to load the same assets over and over. During the QuakeHumanView class construction, it is registered all the necessary media data in the Resource Cache in order to visualize content for the HUD and in-game actors. 

As we know, the QuakeHumanView is the main class that interacts with a human player using controller classes that implement the BaseMouseHandler and BaseKeyboardHandler interfaces. 
The QuakeCameraController class implements these interfaces to record keyboard and mouse events and translate them into commands for a free-fly camera node. Its OnUpdate() method will process the keyboard and mouse state in order to calculate and update the camera transform matrix. The transform matrix is calculated based on the Euler angles which describe the orientation of a rigid body with respect to a coordinate system. In 3-dimensional linear algebra, the orientation is calculated by multiplying rotations about three distinct axis in a certain order. These rotations are also known as yaw, pitch and roll and their angles are defined in the engine as follows:
* Roll is the angle of rotation about the y-axis
* Pitch is the angle of rotation about the x-axis
* Yaw is the angle of rotation about the z-axis

