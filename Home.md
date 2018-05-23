Welcome to the Kizunaai-WebView wiki!  
Here are some Basic usage of MPlayer  
First,this project based on Threejs,so you should import in advance,  
```html
<script src="js/build/three.js"></script>
<script src="js/build/mmdparsers.js"></script><script src="js/libs/ammo.js"></script>
<script src="js/loaders/TGALoader.js"></script>
<script src="js/loaders/MMDLoader.js"></script>
<script src="js/effects/OutlineEffect.js"></script>
<script src="js/animation/CCDIKSolver.js"></script>
<script src="js/animation/MMDPhysics.js"></script>
<script src="js/controls/OrbitControls.js"></script>
<script src="js/Detector.js"></script>
<script src="js/libs/stats.min.js"></script>
<script src="js/libs/dat.gui.min.js"></script>
<script src="js/classie.js"></script>
<script src="js/index.js"></script>
<script src="js/MPlayer.js"></script>
```  
after import all the libs,then you can use MPlayer
It`s simple, just like that:  
```javascript
var mp = new MPlayer;
mp.container = document.getElementById('mplayer');
mp.model = 'pathto/pmx';
mp.motion = ['pathto/vmd'];
mp.bgm = 'pathto/bgm';
mp.camera = ['pathto/camera/vmd'];
```
div with mplayer id are default container,but you can use mp.container to replace it  
other attributes listed must be set or it doesn`t work  
after all you can use mp.ini() to run it.
mp.bg are not used in this version,but i am trying to 
```javascript
mp.ini();
```
last,enjoy MMD!  
Vielen danke
