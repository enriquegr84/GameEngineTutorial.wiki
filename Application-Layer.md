The engine provides an application abstraction class to make distinction on three different types of application software; **console application** is a computer program designed to be used via text-only computer interface, **window application** is a platform-dependent program for windowed interfaces, and **game application** which makes use of the engine components to build programs for entertainment.

Our area of interest is the **game application**, however there is a **window application** sample called TriangleDemoApp in the Demos project, which shows how it can be displayed a triangle on a windowed interface following a few steps. The WindowApplication class is responsible of initializing the necessary systems such as basic core system functions to create a windowed interface, the file system which manages assets used by the program in a specific directory, and the rendering system which draws a triangle using an appropriate graphic effect file. This class is also responsible for running the application in a single loop until the program is terminated, usually after an exit command is received from the core system, and finally to shut it down. We have introduced briefly the program’s cycle of life to show how to implement a simple program in the engine using a minimum number of instructions. However, we have to realize that these instructions hide complicated and laborious implementations of subsystems, which we will explain in greater detail. 

The GameApplication class (Application/GameApplication.h) can be accessed through a singleton instance, which is a common design pattern for accessing major subsystems. The engine uses the singleton as a static global instance to gain direct access to any subsystem such as core system, audio system, rendering system…

```cpp
class GameApplication : public Application, public EventListener
{
public:
	virtual bool OnInitialize();
	virtual void OnTerminate();
	virtual void OnRun();

	eastl::shared_ptr<ResCache> mResCache;
	eastl::shared_ptr<EventManager> mEventManager;
	eastl::shared_ptr<FileSystem> mFileSystem;
	eastl::shared_ptr<Renderer> mRenderer;
	eastl::shared_ptr<System> mSystem;
	struct GameOption mOption;
protected:
	void InitTime();
	unsigned int UpdateTime();

	virtual bool OnEvent(const Event& ev);
	void OnUpdateGame(unsigned int elapsedTime);
	void OnUpdateView(unsigned int timeMs, unsigned int elapsedTime);
        void OnRender(unsigned int elapsedTime);

        GameViewList mGameViews;
};
```

The game initialization starts in a clean and robust way the different parts of the game. Regardless in which platform we are executing the program, the initialization process is order sensitive and involves starting the following services; The core system which handles low level operations for every platform and act as an intermediary between the hardware and the operating system. The rendering system which is used for displaying graphics in either DirectX or OpenGL API, both of them are available and can be easily changed in the project building settings. The file system which is frequently used for other subsystems to perform I/O file operations. The resource cache which is responsible for loading assets on demand. The cache requires of an initial size to have a minimum control of the available memory, and also need to register loaders of different resource types (i.e. images, audio, effects). The game option which is a data structure handled by an XML file that holds players default options. The Event Manager which is the glue that make all the different game subsystems work separately, while still be able to communicate with each other. The timer which initializes and updates a high-resolution timer to satisfy the needs of real-time applications. The time provided by the system doesn’t have sufficient resolution for measuring elapsed times, but the OS and main processors support high-resolution timer which can be accessed in a platform-specific manner. 
There are parts in the initialization process which needs to be handled separately as we show in the code below. Notice the use of a preprocessor symbol exposing platform-specific code to decide at compile time what part of the code will be executed. 

```cpp
bool GameApplication::OnInitialize()
{
#ifdef _WINDOWS_API_
   mSystem = eastl::shared_ptr<System>(new WindowsSystem(mWidth, mHeight));
   mSystem->SetEventListener(this);
   HWND handle = reinterpret_cast<HWND>(mSystem->GetID());
#endif
}
```

The shutdown process undoes everything in the opposite order of initialization, so we can be sure that there isn’t any memory leak due to dependencies between resources. In general, every game system should be deallocated in the reverse order of which they were created and each data structure should be traversed and freed.

```cpp
void GameApplication::OnTerminate()
{
   mFileSystem->RemoveAllDirectories();
   delete GameLogic::mGame;
   GameLogic::mGame = nullptr;
   DestroyNetworkEventForwarder();
}
```

The game is running in a single loop and it updates the game logic and game views once per tick. However modern game engines require of cooperative multitasking techniques to put multiple systems in their own discrete execution time, keeping all different systems decoupled from each other while still be able to run concurrently. During the game loop, the game needs to run the core system services to process any of the OS events and dispatch them to the game application. It also must update the timer by calculating the total live time of the application and the elapsed time in milliseconds as the time difference since the last iteration of the game loop. Both variables are important to update the game logic/views and to render the scene once per game tick. 

```cpp
void GameApplication::OnRun()
{
   if (OnInitialize())
   {
      OnPreidle();
      while (IsRunning())
      {
         if (mQuitting)mSystem->OnClose();
	  mSystem->OnRun();
          const unsigned int elapsedTime = UpdateTime();
	  OnUpdateGame(elapsedTime);
	  OnUpdateView(Timer::GetTime(), elapsedTime);
	  OnRender(elapsedTime);
	  OnIdle();
      }
      OnTerminate();
   }
}
```

The Core system is a collection of routines that are used at the lowest level of any library. The engine provides a standard C/C++ library interface in a single header file Core/CoreStd.h which can be included once to support the following functions:
* Assertions are lines of error-checking code that are inserted to catch logical mistakes and violations of the programmer’s assumptions.
* Memory management provides ways to dynamically allocate portions of memory at request, and free it for reuse when no longer needed. Though we are using the default memory manager which comes with the default C-Runtime libraries, virtually every game engine implements their own custom memory allocation system to ensure high-speed allocations and deallocations and to limit the negative effects of memory fragmentation.
* Data structures and algorithms. A data structure is an arrangement of data in a computer’s memory which are manipulated by algorithms. The most common third-party library currently used is the C++ Standard Template Library (STL). However, the engine uses the EA Standard Template Library since it is an STL implementation intended for use in videogames which emphasis on high performance above all other considerations. 

The engine’s core system handles the target platform, referring to the hardware on which a given operating system (OS) runs. It supports cross-platform development by abstracting their low-level functionalities and restrictions in specific implementations. The System class provides encapsulation for platform-agnostic development (see Application/System/System.h) but currently is only implemented for Windows32 platform. The system handles OS operations for windowed interfaces and for processing different system events such as, device input (mouse and keyboard), graphic user interface (GUI) or user events. Thus, we have implemented an interface which allows the system event to communicate with the game application. It is the event listener class which allows only one derived class such as the game application to be subscribed in order to receive any system event (its definition can be seen in Application/System/EventSystem.h).

```cpp
void System::SetEventListener(EventListener* listener)
{
	mEventListener = listener;
}
bool System::OnPostEvent(const Event& event)
{
	bool absorbed = false;
	if (mEventListener)
		absorbed = mEventListener->OnEvent(event);
	return absorbed;
}
```

The core system also provides the following services: Input Devices, File System, Resource Cache, Event Manager, Process Manager and Threading, which can be accessed through a single header file Core/Core.h. They have been designed without using abstraction, that is, in the same code were added any platform specific code and separated by using preprocessor symbols. For the time being, it has been tested and proved on Windows platform, but the design is not ideal as it will get more complicated as we add more functionality from different platforms.

_Input Devices_. All human interface devices provide input to the game software inside the application layer. Once the application layer handles the raw input, it is handed off to the game view layer, usually for a human player, to interpret the raw input and translate it into a game command. 
The implementation of input devices is platform-dependent and it has been created interfaces to support the most familiar hardware device for a PC, that is, the keyboard and mouse. 
Most forms of input can be broken down into two categories: digital and analog. A digital form of input has a binary state: a button typically is digital, either it is pressed, or it isn’t without any in-between state. An analog form of input has a range of values returned by the device. One common analog device is a joystick, which will have a range of values in two dimensions.
Regardless of the platform or the type of device in use, we will describe core techniques which are commonly applied for controlling the state of the input device. The polling technique is implemented in the engine and consists on reading the hardware devices once per iteration. This means explicitly querying the state of the device, either by reading hardware registers directly or via a higher software interface. A more common technique in advanced game engines is the callback or messages. In this method a human interface device only sends data to the game engine when the state of the controller changes in some way. It registers input callbacks based on the devices of interest, and when they change its state, the callback gets the control.

The BaseKeyboardHandler and BaseMouseHandler are public APIs that implement reactions to events which are sent by their hardware user interface device. These interfaces must be implemented in control classes to convert input from devices to commands that can change the game state. Control objects can attach APIs from any installed device and are guaranteed to receive device input in a standard and predictable way. The source of that control can be, for example, a player or a camera, and it only requires to implement the same interface to fit the unique needs of the control.

