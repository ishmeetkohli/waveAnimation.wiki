# Ocean Wave Simulation

## Goals
This system is designed for bodies of water ranging from a small pond to the ocean as viewed from a island. Although not a rigorous physical simulation, it does deliver convincing, flexible, and dynamic renderings of water. Because the simulation runs entirely on the GPU, it entails no struggle over CPU usage with either artificial intelligence (AI) or physics processes. Because the system parameters do have a physical basis, they are easier to script than if they were found by trial and error. Making the system as a whole dynamic—in addition to its component waves—adds an extra level of life.


## Method
We start by a creating 64 X 64 mesh of nodes holding the information of position and normals placing them equidistant from each other in a homogenous fashion. Then we translate the xyz components of the nodes based on the equations mentioned in the following sections.

To provide variation in the dynamics of the scene, we will randomly generate these wave parameters within constraints. Over time, we will continuously fade one wave out and then fade it back in with a different set of parameters. As it turns out, these parameters are interdependent. Care must be taken to generate an entire set of parameters for each wave that combine in a convincing manner.


##Basic Mathematics Involved :- 
![](http://http.developer.nvidia.com/GPUGems/elementLinks/013equ01.jpg)

where,
Q - A parameter that controls the steepness of the waves.  
A - Amplitude.
D - Direction vector of the wave.
w - frequency (relates to wavelength(L) as 2p/L)
(x,y) - Initial position of the node on x,y plane
![](http://http.developer.nvidia.com/GPUGems/elementLinks/phase-constant.jpg) 



Wavelength (L): the crest-to-crest distance between waves in world space. Wavelength L relates to frequency w as w = 2p/L.
Amplitude (A): the height from the water plane to the wave crest.
Speed (S): the distance the crest moves forward per second. It is convenient to express speed as phase-constant  phase-constant.jpg , where phase-constant.jpg = S x 2p/L.
Direction (D ): the horizontal vector perpendicular to the wave front along which the crest travels.
Then the state of each wave as a function of horizontal position (x, y) and time (t) is defined as:




