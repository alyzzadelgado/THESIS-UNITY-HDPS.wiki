Welcome to the THESIS-UNITY-HDPS wiki!

Hello MOTA Team!!

A few starters on Unity

**Button Normal Color = 242424**

**Button Highlighted Color = 3F98C7**


**Google VR Camera/Player**
1. GameObject -> Create Empty -> Rename to "Main Player" -> Add Component -> Character Controller
2. Drag "Main Camera" to "Main Player" -> Add Component -> Physics Raycaster *(not Physics 2D Raycaster)*
3. Drag GVRRditorEmulator, GVREventSystem, and GVRReticlePointer to "Main Camera"
4. Click "Main Player"-> Add Component -> Autowalk (Script)

**Menu Setup**
1. GameObject -> UI -> Button/Text (or whatever you need)
2. Click "Canvas"
        a. Render Mode: WorldSpace
        b. Event Camera: Main Camera

**Changing Scenes**
1. Click "Main Camera" -> Add Component -> ChangeScene Script
2. Click button -> On Click()
        a. Runtime Only	
        b. Object: Main Camera
        c. Function: ChangeScene.FuncChangeScene
        d. Variable: <name of next scene>
