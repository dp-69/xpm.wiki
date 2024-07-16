In Tutorial 4 we show how to run xpm in multi phase mode to calculate relative permeability on an image with 3 phases (pore, micropore, and solid). 
<img width="486" alt="Screenshot 2024-07-15 at 12 01 04" src="https://github.com/user-attachments/assets/e8694cbd-0e0e-4cb5-a618-7b4a046122ce">

1. Navigate to the xpm image directory [YOUR_RELATIVE_PATH]/xpm/build/Release/bin/images on your system. Here we must first uncompress the image we will use in this tutorial `tar -xf Est_3phase250cubed4micron.raw.tar.gz`. We can also view the image characteristics with `cat Est_3phase250cubed4micron.txt`. It is very important to note that in this image the pores (voids) are labelled with the value 0. The image is also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. Furthermore, we note that there are only 3 unique values in the image corresponding to the values of pore, micropore, and solid. The image must not contain any other values. 

```
Size: 250 250 250
res 4 mum
pore=0
solid=2
micropores=1
```

1. Navigate to the xpm tutorial 4 directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/tutorials/tutorial4` on your system. Here you will see a file called config_tutorial4.json. This is the config file we will use for running this simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial4.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the xpm executable. 
```json
{
{
  "image": {
    "path" : "../../images/Est_3phase250cubed4micron.raw",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 2
    }  
  },
```

3. The next section is where we define information about the microporous phase(s). In this case there is only one microporous phase and its value is 1. Here we also assign its porosity and permeability in mD. We also define it's multiphase characteristics including its capillary pressure and relative permeability. Here we point to the drainage (pc0 & kr0) and imbibition (pc1 & kr1) capillary pressure curves that we will define in the next section. 
```json
 "darcy": [
    /* poro (fraction)
     * perm (mD)
     */
    { "value": 1, "poro": 0.329, "perm": 0.0315, "cap_press": ["pc0", "pc1"], "rel_perm": ["kr0", "kr1"]
	}
],
```
4. In the variables section is where we define the capillary pressure and relative permeability curves for each phase. They can be either in line or regular json tables as shown below. 

```json
"variables": {
    "pc0" : [                                                                     // inline table
      0.001141, 1.097684e+08,
      0.001318, 9.976737e+07,
      0.001580, 8.917102e+07,
      0.002193, 7.576140e+07,
      0.002944, 6.677303e+07,
      0.003803, 5.723530e+07,
      0.005231, 4.732224e+07,
      0.008401, 3.776664e+07,
      0.014630, 2.867924e+07,
      0.035144, 1.967796e+07,
      0.085182, 1.414999e+07,
      0.135206, 1.218088e+07,
      0.185287, 1.076364e+07,
      0.235445, 9.958973e+06,
      0.285527, 9.201598e+06,
      0.335890, 8.605756e+06,
      0.386615, 8.102170e+06,
      0.436821, 7.557551e+06,
      0.487155, 7.143877e+06,
      0.537323, 6.838771e+06,
      0.588595, 6.417655e+06,
      0.639016, 6.037906e+06,
      0.689444, 5.665982e+06,
      0.793845, 5.665982e+06,
      0.844544, 5.598020e+06,
      0.896493, 5.396315e+06,
      0.947452, 5.218747e+06,
      1.000000, 2.837239e+06
    ],
    "pc1" : [[0.001109, 1.097684e+08], [0.002081, 6.393711e+07], [0.003093, 5.335029e+07], [0.004389, 4.435900e+07], [0.007044, 3.473519e+07], [0.013051, 2.543498e+07], [0.031868, 1.641115e+07], [0.081965, 1.056322e+07], [0.132033, 8.842769e+06], [0.182109, 7.732917e+06], [0.232246, 7.064701e+06], [0.282533, 6.489907e+06], [0.332576, 6.009252e+06], [0.383099, 5.658595e+06], [0.433219, 5.310559e+06], [0.483307, 4.951882e+06], [0.534057, 4.564347e+06], [0.584784, 4.075941e+06], [0.635082, 3.758768e+06], [0.685491, 3.188287e+06]],
    "kr0": [
      [0.018006, 2.640943e-05, 0.093010, 4.027103e-04, 0.168171, 1.080329e-03, 0.243182, 2.057373e-03, 0.318300, 3.974456e-03, 0.393701, 7.424769e-03, 0.468938, 1.501114e-02, 0.544174, 5.249367e-02, 0.620258, 9.381911e-02, 0.695897, 1.752992e-01, 0.771625, 2.232070e-01, 0.846732, 3.129334e-01, 0.923965, 4.342506e-01, 1.000000, 1.000000e+00],
      [[0.018006, 9.853437e-01], [0.093010, 8.867584e-01], [0.168171, 7.531006e-01], [0.243182, 6.618532e-01], [0.318300, 5.582312e-01], [0.393701, 4.511272e-01], [0.468938, 4.274975e-01], [0.544174, 3.588589e-01], [0.620258, 2.304018e-01], [0.695897, 7.069218e-02], [0.771625, 6.008966e-02], [0.846732, 5.907953e-08], [0.923965, 2.416029e-09], [1.000000, 0.000000e+00]]
    ],
    "kr1": [
      [[0.000000, 0.000000e+00], [0.075284, 8.619198e-04], [0.150583, 2.846186e-03], [0.225762, 6.034757e-03], [0.301270, 1.044402e-02], [0.376387, 1.723958e-02], [0.451551, 2.758141e-02], [0.526632, 4.614612e-02], [0.602149, 8.281718e-02], [0.678383, 1.265639e-01], [0.707338, 1.353309e-01]],
      [[0.000000, 1.000000e+00], [0.075284, 9.168404e-01], [0.150583, 8.205909e-01], [0.225762, 7.106424e-01], [0.301270, 6.316250e-01], [0.376387, 5.486805e-01], [0.451551, 4.074111e-01], [0.526632, 2.754497e-01], [0.602149, 1.160735e-01], [0.678383, 0.000000e+00], [0.707338, 0.000000e+00]]
    ]
  },
```

5. The next section is where we define the contact angle and solver settings. We can set the maximum capillary pressure to tune the irreducible water saturation and set the contact angle anywhere between 0 and 59 degrees. Note: xpm cannot do larger contact angles in the macroporosity due to limitations in the PNM extract software on which xpm is built. This will be a target of future development. If we are running the simulation multiple times, we can choose to use the cached values and save the values to use in the future. We also set the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! We also set a convergence tolerance and a maximum number of iterations. 
```json
"macro" : {
    "contact_angle" : 59
  },
"solver" : {
    "cache" : { "use" : true, "save" : true },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19
  },
```
6. The last section is where we set the display settings, save settings, and invasion percolation settings. As we are calculating relative permeability we want to display saturation and turn invasion percolation and occupancy images on. Capillary pressure and relative permeability sw step are used in multiphase 
calculations to define the step between simulation points. Here they are set with a relatively large step for simulation speed, but these can be adjusted for a more precise solution. Capillary sw steps are less computationally expensive than relative permeability sw steps.  
 
```json
"report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : on, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05, /* 0.075 */
    "max_capillary_pressure" : 1e7,
  }
}
```

7. Save any changes you have made `ESC :wq`

8. Navigate to the location of the xpm executable and run xpm as an administrator. `./xpm [YOUR_RELATIVE_XPM_PATH]/tutorials/tutorial4/config_tutorial4.json`. You will see that first it runs pnextract, followed by the multi-scale permeability solver:
```
=========== pnextract end ===========

network
  nodes: 1,539
  throats: 1,250
  (connected)
  isolated 1366 nodes
  inlet perm: 0.217310 mD
  outlet perm: 0.217310 mD
  residual: 6.506e-10, iterations: 15

image
  total: 15,625,000
  void:  1,283,635
  solid: 4,498,372
  darcy: 9,842,993
  total porosity: 28.94%

connectivity (isolated components)... done
  eff. porosity: 28.84%
  macro: 1,536
  darcy: 9,824,793

matrix
  decompose 24 (4, 3, 2) procs... done
  input build... done
  input store [892 MB]... done
  solve hypre MPI... done 23s
  cached
  inlet perm: 0.316244 mD
  outlet perm: 0.315834 mD
  residual: 2.744e-09, iterations: 19

3D faces... done 0s

graph... done 1s
  9,826,330 vertices
  29,193,802 edges

full decremental connectivity... (async)

ph1 | hash: fb3c506f5948b271 | store: 0 s, solve: 5 s
ph0 | hash: d5c7af1811faf014 | store: 7 s, solve: 21 s
ph1 | hash: 7500745b1da69e33 | store: 0 s, solve: 5 s
ph0 | hash: 18a89d73f81ee091 | store: 9 s, solve: 22 s
ph1 | hash: 92a65d2ca57d762a | store: 8 s, solve: 22 s
ph0 | hash: c7f6b579e2840ffe | store: 5 s, solve: 20 s
ph1 | hash: 794425446fd80af1 | store: 6 s, solve: 22 s
ph0 | hash: fe866ce2b09d7a0b | store: 8 s, solve: 22 s
ph1 | hash: 6d5d2649183727c8 | store: 8 s, solve: 22 s
ph0 | hash: 514d8ea6148a69b0 | store: 7 s, solve: 21 s
ph1 | hash: f083a98bdc0634d0 | store: 6 s, solve: 22 s
ph0 | hash: c422cf0c5f62ce28 | store: 6 s, solve: 21 s
ph1 | hash: b937796910cda7bb | store: 5 s, solve: 23 s
ph0 | hash: 6ce9bfda7c30c7c2 | store: 8 s, solve: 23 s
ph1 | hash: 685ef9142f6f70c5 | store: 10 s, solve: 23 s
ph0 | hash: f6586f77bc25b48e | store: 0 s, solve: 5 s

euler tour... done 4s

ph0 | hash: 2e51e2811652e4ea | store: 6 s, solve: 26 s
ph1 | hash: 302a6e48f58fe9ae | store: 6 s, solve: 22 s
ph0 | hash: aa4ab9a631e5ec33 | store: 10 s, solve: 23 s
ph1 | hash: bd303fb59a51049f | store: 8 s, solve: 22 s
ph0 | hash: ab6709116f674041 | store: 8 s, solve: 23 s
ph1 | hash: bd357dd460121fd3 | store: 8 s, solve: 24 s
ph0 | hash: a7d89355656a1eaf | store: 6 s, solve: 23 s
ph1 | hash: aa740a1f68047fc0 | store: 6 s, solve: 23 s
ph0 | hash: 4019854d0665c706 | store: 7 s, solve: 25 s
ph0 | hash: 620c33e317be5e82 | store: 6 s, solve: 26 s

done (invasion percolation)
```
You should see something like this for the visualisation:
<img width="1376" alt="Screenshot 2024-07-15 at 20 36 17" src="https://github.com/user-attachments/assets/3f1097b5-86ba-4a25-bd94-092a1d5f0959">

The dotted lines are the input values for the microporous data. The solid lines are the calculated relative permeability and capillary pressure. You can extract the relative permeability and capillary pressure data by right clicking on the curves or by rerunning the simulation with the -G flag which will print a json file with the results in the results folder. 
