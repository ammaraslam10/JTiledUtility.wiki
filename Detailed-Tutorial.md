_Note: This tutorial requires the knowledge of [Moving around a map (Camera)](https://github.com/ammaraslam10/JGameEngine/wiki/Moving-around-a-map-(Camera)) and prior Tutorials_

It is quite hard to manually know and understand the exact position of Objects, to simplify this, a class [`JTiledUtility`](https://github.com/ammaraslam10/JTiledUtility) can be added to the project. This will allow for the addition of maps created on the [Tiled Map Editor](https://www.mapeditor.org/) to be imported and used by the engine.

To create a map, open the editor create a new map (File->New Map)
The class will accept only the following configuration:

<img src="https://user-images.githubusercontent.com/40186412/90038199-96424f80-dcde-11ea-9615-4a1918f0b4e9.png" height="300px">

Orientation: Orthogonal

Tile Layer Format: CSV

Tile render order: Right Down

Map Size: Fixed

Width: [Any]

Height: [Any]

**Tile Size**

Width: [Any]

Height: [Any]

Now, a tileset needs to be created (File->New Tileset), Sample tileset files can be found on google images ("rpg maker tileset")

<img src="https://user-images.githubusercontent.com/40186412/90039191-bf171480-dcdf-11ea-91b8-076b82a36c65.png" height="300px">

Embed in map, margin and spacing they aren't supported. The image file needs to be selected. The map, the tileset and the image that the tileset uses, they all need to be placed in the project folder. Relative paths are used to locate these files.

At the bottom left, there are the tilesets that are currently open, make sure you only use a single tileset. click on a tile, and drag it on the map to create a map. on top right, there's a layer section. More tile layers can be added to make objects appear "over" one another

<img src="https://user-images.githubusercontent.com/40186412/90039981-d1de1900-dce0-11ea-9eb6-e41076831793.png" height="300px">

The tile layer represents everything that can be drawn, but we want to automatically define collisions as well for the walls. For this, Tiled has Object layers. Each Object layer in tiled will be interpreted as Class by JTiledUtility. So, we can create an Object Layer called "Tree" and draw rectangles around the tree.

<img src="https://user-images.githubusercontent.com/40186412/90040704-b4f61580-dce1-11ea-9550-9ef4f43dc62d.png" height="300px">

Each rectangle is a `CollisionMask` to JTiledUtility. When everything is done, we save the map and start writing code!

The code from  [Moving around a map (Camera)](https://github.com/ammaraslam10/JGameEngine/wiki/Moving-around-a-map-(Camera)) can be applied here as
well, to avoid any unnecessary explanation.

The only difference is the creation of a `JTiledUtility` Object.
```Java
public TutorialGame() {
        this.setWindow("Tutorial Game");
	
	JTiledUtility u = new JTiledUtility(this);
}
```
Before loading the map, we should prepare the list of the classes that the utility will use. In the above example, we only created one object layer, so we need to create one class corresponding to that layer. We add all of the classes in an ArrayList.
```Java
	ArrayList<Class> class_list = new ArrayList<>();
	class_list.add(DummyTree.class);
```
Finally, we redefine the Game Space, This will clear the previous Objects and resize the area of collisions to the size of the map, and then draw the map and create the objects defined on the map. It will return a 2D array of object references that it created during the processing. Each row represents an object layer and each column will be a single object of that Class
```Java
	ArrayList<ArrayList<JGameEngine.Object>> objects = u.setGameSpace("MyMap.json", class_list);
```

Full Code:
```Java
// I do nothing
class DummyTree extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    public DummyTree(JGameEngine e) { 
	this.e = e; 
    }
    @Override public void start() {}
    @Override public void update() {}
    @Override public void collision(JGameEngine.Object with) {}
}
class DummyBox extends JGameEngine.Object implements JGameEngine.Collision {
    JGameEngine e;
    JGameEngine.CollisionMask mask;
    public DummyBox(JGameEngine e) { 
	this.e = e;
    }
    @Override public void start() { 
	x = 64; y = 32;
	mask = e.collisionMaskAdd(this, 0, 0, 32, 32);
	e.cameraFollow(this, -(e.cameraWidth() / 2) + 16, -(e.cameraHeight() / 2) + 16);
    }
    @Override public void update() {
	double movement = 7 * e.deltaTime;

	// Check
	if(e.keyPressing("left") && e.collisionBoxTest(x - movement, y, movement, 32).size() == 0) 
	    x -= movement;
	if(e.keyPressing("right") && e.collisionBoxTest(x + 32, y, movement, 32).size() == 0) 
	    x+= movement;
	if(e.keyPressing("up") && e.collisionBoxTest(x, y  - movement, 32, movement).size() == 0) 
	    y-= movement;
	if(e.keyPressing("down") && e.collisionBoxTest(x, y + 32, 32, movement).size() == 0) 
	    y+= movement;

	e.drawColor(e.color(0, 0, 0));
	e.drawRect(x, y, 32, 32);
    }
    @Override public void collision(JGameEngine.Object with) { }
}
class TutorialGame extends JGameEngine {
    public TutorialGame() {
        this.setWindow("Tutorial Game");
	
	JTiledUtility u = new JTiledUtility(this);	
	ArrayList<Class> class_list = new ArrayList<>();
	class_list.add(DummyTree.class);
	ArrayList<ArrayList<JGameEngine.Object>> objects = u.setGameSpace("MyMap.json", class_list);
        
	this.cameraDistance(0.25);
	this.objectAdd(new DummyBox(this));    
    }
    public static void main(String[] args) {
        TutorialGame t = new TutorialGame();
    }
}
```
Code Output:

<img src="https://user-images.githubusercontent.com/40186412/90043881-3059c600-dce6-11ea-98a0-f1a314ba50b9.gif" width="500px">

***

Note: Sometimes we want objects in a single layer to be distinguishable from each other. Each JGameEngine Object has a String attribute "name", 
1. Select an Object on Tiled
2. Right click -> Properties
3. Change the name

This tree object will have the `name` "Special Tree", it is accessible as obj.name
<img src="https://user-images.githubusercontent.com/40186412/90044218-c42b9200-dce6-11ea-9dcd-a78a3e371a1e.png" height="300px">
