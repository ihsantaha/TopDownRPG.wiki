In order to help new contributors get on board quickly, I have laid out each essential feature into a list of steps to cut straight to the chase. The order of sections do not have to be in the order demonstrated below, and not all steps are necessary. However, sticking to the script is recommended to get up to speed as quickly as possible. You are only expected to understand Git at this point. Good luck!

The following is a living Unity documentation source for solutions to most common problems of game engines: 

**Getting Started**
01. Download and install the latest version Unity from the following link: https://store.unity.com/download-nuo
02. Read and accept the Terms
03. Click on the Unity Download button.
04. Choose a name, a 2D Template, and a location to save your project, all of which are available in the initial window
05. Go to the layout tab in the top right and choose Tall
06. Go to the Project window's menu and choose single column
07. Go to the window tab on the top and choose 2D then Tile Palette
08. Arrange the work space to view the Tile Palette, Hierarchy, Game, Project, and Inspector windows
![Unity Sample Layout](![](file:///C:/Users/ihsan/Desktop/Repo/Games/General/Artwork/Screen%20Shots/Unity%20Sample%20Layout.PNG))

**Import Assets**
01. Import your artwork assets
02. Take a peek at how the assets are organized, or choose your own structure if you are comfortable with a different style

# Level Design
**Tilemap**
01. Create a new tile map: Hierarchy > Create > 2D Object > Tilemap
02. Rename the tile map in the Inspector and note that the Tile Palette's Active Tilemap will update accordingly
03. As an example, see the first tile map Foreground_Tilemap
03. Create a new palette: Tile Palette > Create New Palette > Choose a name and select Create
04. You will be prompted to choose a location to save the new palette
05. Save your palettes as Sprites > Tilemap > Palettes
06. You must now add a sliced image from the Project window into the Tile Palette
07. As an example, the first image is stored in Sprites > Environment > Levels > Level_0 > level_0_foreground.png
08. Select the image, then go to the Sprite Mode field in the Inspector and change it from Single to Multiple
09. Select apply at the bottom of the Inspector
10. Open the Sprite Editor in the Inspector
11. Select the Slice tab in the Sprite Editor to open the Slice panel and choose:
    * Type: Grid by Cell Size
    * Width: Depends on the tile you created. The first example is 64 pixels
    * Height: Depends on the tile you created. The first example is 64 pixels
12. Keep everything else default and click Slice. The Slice panel will close, then click apply in the Sprite Editor
13. The level_0_foreground.png sprite will now contain the sliced images within it
14. Change the Pixels Per Unit in the Inspector to match the size of the sliced images, for example 64 pixels in our case
15. Click apply at the bottom of the inspector, then drag the level_0_foreground.png sprite into the Tile Palette
16. You will be prompted to save your new tile assets into a location
17. Save the tile assets as Level_0 (or Ground) in Sprites > Tilemap > Tiles

**Tilemap Collision**
1. Add a Tilemap Collider 2D and Composite Collider 2D component (to your desired tile map)
2. A Rigidbody 2D component will become available after adding the Composite Collider. Set its Body Type property to 
   Static
3. Check the Tilemap Collider 2D's 'Used By Composite' property to collide only with the tile map's surface
4. A player can get stuck to a wall while in mid-air due to friction. To avoid this, create a new folder called Materials 
   in the Project window, then create a new Physics 2D material with any name you prefer. We recommend you use the same
   name as the tile map layer you are going to collide with
5. Set the friction property of the material to 0, then drop it into the tile map's Rigid Body 2D component's Material 
   property

Note: 
From here on, anything consisting of setting or changing something usually refers to a property field in the inspector window, when a specific object or item is selected from the hierarchy or project window

**Parallax**
1. Create a tile map for each depth like foreground, mid-ground, and background
2. Paint your tiles and set the Z depth upward for layers meant to be farther away
3. Change the camera's projection to perspective

**Animated Tiles**
1. Download 2D extras zip file from the following link: http://github.com/Unity-Technologies/2d-extras
2. Extract the zip file and drag the Assets folder within it to our Tilemap folder
3. Import your sprite sheets into a designated folder. Our example is in Sprites > Environment > Animated_Tiles
4. Slice your sprite sheets accordingly
5. Create a new Animated Tile in Sprites > Tilemap > Tiles > Animated_Objects (or whatever name you prefer)
6. Select the animated tile in the project window and set the number of frames for the desired animated tile in the 
   'Number of Animated' field
7. An array of sprite holders will appear in which you must drag in each individual frame of the sliced sprite sheet
8. Now create a new palette and drag the animated tile into it. Our example is Sprites > Tilemap > Palettes > Animated 
   Objects. Note that only one animate tile is dropped in and not the sprite sheet containing all sliced images

**Brushes**
1. For some objects, it would be best to use them as prefab brushes, so create a folder called Brushes
2. Create a prefab brush in the project window and put it in the Brushes folder, so Sprites > Tilemap > Brushes
3. Select the item you want to make a prefab brush, in our case a key, and slice it as you would with a tile
4. Select the first sliced image and drag it into the hierarchy window, then drag it back into the project window to turn 
   it into a prefab
5. You can delete the the image from the hierarchy window
6. Create a new folder called Prefabs and place the new prefab inside
7. Select the prefab, then set the size property to 1 and drag the prefab into the Element 0 property which only appears 
   after setting the size
8. You should now be able to choose the new brush in the Tile Palette window at the bottom where it says Default Brush

**Note About Pixel Issues**
I noticed strange grid lines appearing on certain levels like every five grids, and other lines that appear when you move or zoom in/out of the scene. Most answers online will say go to Edit > Project Settings > Quality and turn Ant Aliasing off. Sometimes you may want to turn them off for different quality levels to be on the safe side. Other answers involve more complicated methods, and one even includes creating a new material with default settings but pixel snap turned on. I had to use the first and last options, and I had to turn the Filter Mode property of my images to Point. Just be cautious of all these methods as a combination may be required for best results.
UPDATE (9/8/2020) : Use Orthographic View
 
# Character Interaction
**Setup**
1. Slice all of your character's images as we did with for the tile palettes
2. Create an empty object in the hierarchy (shortcut = Ctrl + Shift + N)
3. Rename it to Player and drag the first image of your idle sprite sheet into the player object
4. Create a folder called Scripts in the Project window
5. Create a script called Player in the Scripts folder
6. Add a Rigidbody 2D and Box Collider 2D component to the player object in the Inspector
7. Resize the Box Collider edges as necessary

**Player Script**
Actual code will not be explained here, rather in the scripts them selves as we try to provide efficient but comprehensive
explanation to our code. This may be updated however.

**Cinemachine**
1. Window > Package Manager > All > Cinemachine > Install
2. Cinemachine should appear above as a tab next to the Window tab
3. Cinemachine > Create Virtual Camera
4. Rename the camera in the Hierarchy window to CM Follow Camera
5. Drop the Player object from the Hierarchy window to the Follow property of the new camera

**Player Animation**
1. Window > Animation
2. Select the sprite in the Player object in the Hierarchy window
3. In the Animation window, Click on Create
4. You will be prompted to store the animation in folder. We chose Sprites > Characters > Player > Animations
5. An Animator component will be added to the sprite in the Player object and the Animation window will have Idle selected
6. Drop the Idle sprite sheet's sliced images in the Animation window
7. Adjust the Samples property (frames per second), hit the record button in the Animation window (the sprite must be 
   selected), then click on play and stop after all frames are run through to save the animation

**Transition Between Animations**
1. Create new animations accordingly be creating a new clip from the drop-down containing the first animation in the 
   Animations window
2. Select the sprite in the Player object and double click the controller name in the Controller property of the Animator 
   component to open the Animator window
3. Here you can right click on animation states generated by the animations you create
4. To make a transition between two states, right click on the animation state and select Make Transition, then drag the 
   endpoint to the other animation state you wish to transition to
5. Create a float, Boolean, trigger, etc under the Parameters tab of the Animator window and use them to create conditions 
   in the Inspector when a transition arrow is selected
6. Select the animation states in the Animator window to edit features in the Inspector like Has Exit Time, Transition 
   Duration, Transition Offset and more
7. Select the animations in the Project window to check the Loop Time property on or off in the Inspector
8. The rest must be learned through the code sample