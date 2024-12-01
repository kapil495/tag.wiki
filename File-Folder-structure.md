## 1. **assets**  
   _Contains all the images, audio files, and other media._

## 2. **game_definers**  
   _All the game logic is here. every function , gamescene , and many things are here_  

   2.1 **animate**  <br>
 _functions responsible for breaking sprite sheet to actual frames._
   - `chasers.js`  
 _function responsible for sprite sheet to actual chasers frames _

   2.2 **keys**  <br>
_functions for key states used by game.if pressed or not_
   - `states.js`

   2.3 **load**  <br>
_functions for loading all the assets _
   - `arrows.js`  
   - `background.js`  
   - `chasers.js`  
   - `maps.js`  
   - `runners.js`

   2.4 **maps**  
   - `image_A.png`

   2.5 **scenes** <br> 
_functions for all scenes used in game_
   - `gameScene.js`

   2.6 **set**
_functions for setting initial positions_
   - `arrows.js`  
   - `background.js`  
   - `chasers.js`  
   - `maps.js`  
   - `runners.js`

   2.7 **statics**
_contains the static data for setting all the background , loading , spritesheet frames configuration _  
   - `arrows.js`  
   - `backgrounds.js`  
   - `chasers.js`  
   - `chasersAnims.js`  
   - `keys.js`  
   - `runners.js`  
   - `runnersAnims.js`

   2.8 **update**<br>  
_functions for updating each visual in game_
   - `arrows.js`  
   - `background.js`  
   - `chasers.js`  
   - `maps.js`  
   - `runners.js`

3. **helperFunctions**  <br>
_functions used by backend services are here_

   3.1 **common**  
_functions used by more than 1 service_
   - `createPortal.js`  
   - `createPortals.js`  
   - `logActiveRoutes.js`

   3.2 **main**  
   - (No specific files listed)

   3.3 **mainRoutes**  
   - (No specific files listed)

   3.4 **mapRoutes**  
   - `uploadImages.js`

   3.5 **maps**  
   - `getBaseNames.js`  
   - `mapEncoder.js`  
   - `saveImages.js`  
   - `saveJson.js`

   3.6 **mapsHelperFunctions**  <br>
_ functions for creating map and uploding to database_
   - `getBasePath.js`  
   - `newOrigin.js`  
   - `relativeCoordinates.js`  
   - `shiftOrigin.js`

4. **mainConfig**  <br>
   _ Contains configuration files for the index.js. _  
   - `portals.json`
_ by adding the path of the directory . all the files inside that can be used by anywhere in the code. served by index.js_

5. **mapConfig**  <br>
   _Contains map-specific creating configuration files._  
   - `portals.json`
_ by adding the path of the directory . all the files inside that can be used by anywhere in the code. served by maps.js_
6. **maps**  
   _Folder for map-related HTML and CSS files._  

   6.1 **create**  
   - `index.css`  
   - `index.html`  
   - `index.js`

7. **public**  
   _Contains publicly accessible files like HTML, JS, and client-side assets._  
   - `game.js`  
   - `index.html`

8. **src**  
   _Contains the main game logic and Phaser.js setup._  
   - `main.js`  
   - `phaser.js`

9. **testMaps**  
   _Contains test map data in JSON format._  
   - `first.json`

10. **uploads**  
    _Stores uploaded game assets or images._  
    - `image_A.png`
