In tutorial 5 we will use three high resolution (fully-resolved) images of the microporous phases to calculate porosity and permeabilities and feed this information into a lower resolution 5-phase image of a microporous carbonate (pore, grain, & three phases of microporosity). 


<img width="977" alt="Screenshot 2024-07-17 at 10 00 20" src="https://github.com/user-attachments/assets/d08030df-63fc-40bd-9f63-ade44817d51e">

(A-C) Three fully resolved images of carbonate microporosity at varying porosity at a resolution of 32nm. (D) Micron scale image of carbonate rock at a resolution of 4 microns with solid (white), three under-resolved microporous phases (grey), and pore (invisible).

1. The first step is to calculate the porosity, permeability and relative permeability of the microporous phase using three high-resolution images of the microporosity. Navigate to the xpm image directory [YOUR_RELATIVE_PATH]/xpm/build/Release/bin/images on your system. Here we must first uncompress the images we will use in this tutorial `tar -xf Est_5phase250cubed4micron.raw.tar.gz` and `tar -xf Est_Nano.raw.tar.gz`, `tar -xf Est_Nano_Erode.raw.tar.gz`, `tar -xf Est_Nano_Dilate.raw.tar.gz`. We can also view the image characteristics with `cat Est_5phase250cubed4micron.txt` and `cat Est_Nano.txt`. It is very important to note that in all of these images the pores (voids) are labelled with the value 0. The images are also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. Furthermore, we note that in the nano images there are only 2 unique values in the image corresponding to the values of pore and solid. In the 5 phase image there are only 5 unique values in the image corresponding to the values of pore, 3 phases of micro, and solid.The image must not contain any other values. 

```
cat Est_5phase250cubed4micron.txt
Size: 250 250 250
res 4 mum
pore=0
solid=4
micropores=1-3
```
```
cat Est_Nano.txt
Size: 191 191 192
res 0.032 mum
pore=0
solid=1
```

1. Navigate to the xpm directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/tutorials/tutorial5` on your system. Here you will see three file called config_tutorial5_nano1.json, config_tutorial5_nano2.json, and config_tutorial5_nano3.json. These are the config files we will use for running the nano scale simulations. 

2. Open the first config file in your favourite text editor. `vi config_tutorial5_nano1.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file. 
```json
{
  "image": {
    "path" : "../../images/Est_Nano.raw",
    "size" : [191, 191, 192],
    "resolution": 32e-9,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 255
    }  
  }, 
```

3. The next section is where we define the solver settings. If we are running the simulation multiple times, we can choose to use the cached values and save the values to use in the future. We also set the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! We also set a convergence tolerance and a maximum number of iterations. 
```json

"solver" : {
    "cache" : { "use" : false, "save" : false },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19,
  },
```
4. The last section is where we set the display settings, save settings, and invasion percolation settings. As we are calculating absolute permeability on an image no microporosity we want to display pressure and turn invasion percolation and occupancy images off. Capillary pressure and relative permeability sw step are not used in single phase calculations, but are mandatory in the input file and can be ignored in this case. 
```json
"report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : true, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05 /* 0.075 */
  }
}
```

5. Save any changes you have made `ESC :wq`. Then repeat steps 2-5 for the other two nano config files.

6. Navigate to the location of the xpm executable and run xpm as an administrator with the flag -G to write the output to a file. `./xpm -G [YOUR_RELATIVE_XPM_PATH]/tutorials/tutorial5/config_tutorial5_nano1.json`. In this case it will only run pnextract as there is no microporous phase. Repeat for the other two nano config files. 

<img width="1283" alt="Screenshot 2024-07-17 at 10 53 48" src="https://github.com/user-attachments/assets/67dabd69-a3e6-4c08-bd71-f942aabb5513">


The pressure rendered in the pore-networks and the corresponding relative permeability curves run without the -G flag (gui enabled). 

7. Cat the output files to show the calculated porosity, permeability, capillary pressure, and relative permeability. `cat results\Est_Nano\phi_k_kr_pc.json`. Then repeat this for the other two nano config files. 

```json
{
  "cap_press": [
    [
      [
        0.011974885502353594,
        64939326.28242544
      ],
      [
        0.04937202407873431,
        35589988.98555861
      ],
      [
        0.09948828578931768,
        26484290.330381755
      ],
      [
        0.14949445550641005,
        23511981.98544604
      ],
      [
        0.2071507840392236,
        22700743.458072826
      ],
      [
        0.6341217911471122,
        20299475.95182315
      ],
      [
        0.6851059569780489,
        16814899.06462291
      ],
      [
        0.7490924966096708,
        15077216.918635888
      ],
      [
        0.8004618639826582,
        13752042.627786055
      ],
      [
        0.8547804824125848,
        11873752.71886782
      ],
      [
        0.9139602307205001,
        9706749.502682341
      ],
      [
        0.9705855917979371,
        8250683.011725121
      ],
      [
        0.9924104241157422,
        4627560.14069938
      ]
    ],
    [
      [
        0.0023073624613257153,
        113685997.47872543
      ],
      [
        0.007346980091288919,
        63802610.0371714
      ],
      [
        0.024702811585388538,
        35618350.73035901
      ],
      [
        0.07473229703968984,
        21382992.05365249
      ],
      [
        0.1248305841353744,
        17028754.397419065
      ],
      [
        0.17585930097749766,
        14607808.107158206
      ],
      [
        0.22750802841552129,
        13086562.638962938
      ],
      [
        0.27805967327273406,
        10398055.999478841
      ],
      [
        0.3316888563346167,
        8149422.342544308
      ],
      [
        0.38280262445179747,
        6233225.741310097
      ],
      [
        0.4025323593940022,
        5345233.733758052
      ]
    ]
  ],
  "perm": 0.031538637420419784,
  "poro": 0.32185218843590263,
  "rel_perm": [
    [
      [
        [
          0.0,
          0.0
        ],
        [
          0.04937202407873431,
          0.0003885060415477891
        ],
        [
          0.09948828578931768,
          0.0013673636188360247
        ],
        [
          0.14949445550641005,
          0.0024363978877557555
        ],
        [
          0.2071507840392236,
          0.004168838267570585
        ],
        [
          0.6341217911471122,
          0.022227239276683696
        ],
        [
          0.6851059569780489,
          0.07340747892649267
        ],
        [
          0.7417446470956772,
          0.12696887712572008
        ],
        [
          0.7948561552810224,
          0.20448530130878528
        ],
        [
          0.8477976719903604,
          0.36691162507010644
        ],
        [
          0.8984562781189764,
          0.6124181924174656
        ],
        [
          0.9488211245002788,
          0.7711618872445438
        ],
        [
          1.0,
          1.0
        ]
      ],
      [
        [
          0.0,
          1.0
        ],
        [
          0.04937202407873431,
          0.831531584617928
        ],
        [
          0.09948828578931768,
          0.6001178623978104
        ],
        [
          0.14949445550641005,
          0.20037357572960618
        ],
        [
          0.2071507840392236,
          0.1985843888140414
        ],
        [
          0.6341217911471122,
          0.0
        ],
        [
          0.6851059569780489,
          0.0
        ],
        [
          0.7417446470956772,
          0.0
        ],
        [
          0.7948561552810224,
          0.0
        ],
        [
          0.8477976719903604,
          0.0
        ],
        [
          0.8984562781189764,
          0.0
        ],
        [
          0.9488211245002788,
          0.0
        ],
        [
          1.0,
          0.0
        ]
      ]
    ],
    [
      [
        [
          0.0,
          0.0
        ],
        [
          0.050257069016801215,
          0.0012373748930918824
        ],
        [
          0.10039905396426088,
          0.004317217076608721
        ],
        [
          0.15041244430061798,
          0.008567328445047522
        ],
        [
          0.20061510477986,
          0.013913628179181627
        ],
        [
          0.251441566131778,
          0.023110434707482735
        ],
        [
          0.3069738159986798,
          0.033402307050487384
        ],
        [
          0.36498554331379535,
          0.03574675259550845
        ],
        [
          0.4025323593940022,
          0.036109993085899676
        ]
      ],
      [
        [
          0.0,
          1.0
        ],
        [
          0.050257069016801215,
          0.8610032147221219
        ],
        [
          0.10039905396426088,
          0.6997165404098677
        ],
        [
          0.15041244430061798,
          0.5539211209270758
        ],
        [
          0.20061510477986,
          0.3715436384663826
        ],
        [
          0.251441566131778,
          0.0
        ],
        [
          0.3069738159986798,
          0.0
        ],
        [
          0.36498554331379535,
          0.0
        ],
        [
          0.4025323593940022,
          0.0
        ]
      ]
    ]
  ]
}
```

8. Next we can set up the simulation for the micron scale simulation using these porosity, permeability, capillary pressure, and relative permeability values for the three phases of microporosity. Navigate to the tutorial directory and open the config file in your favourite text editor. `vi config_tutorial5_micro.json`. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file.
```json
{
  "image": {
    "path" : "../../images/Est_5phase250cubed4micron.raw",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, /* void = 0 for pnextract */
      "solid" : 4
    }  
  },
```
9. Next we define the Darcy elements based on the nano-scale results file. We will use the lower porosity nano results for phase 1, the middle for phase 2, and the higher for phase 3. This assumption is based on the choices made during segmentation of this sample, where higher greyscale values correspond to lower porosity. 
```json
  "darcy": [
    /* poro (fraction)
     * perm (mD)
     */
    { "value": 1, "file": "../../results/Est_Nano_Erode/phi_k_kr_pc.json", 
      "value": 2, "file": "../../results/Est_Nano/phi_k_kr_pc.json",
      "value": 3, "file": "../../results/Est_Nano_Dilate/phi_k_kr_pc.json"
	}
```
10. The solver and report sections remain the same as the nano simulation. 

```json
 "solver" : {
    "cache" : { "use" : false, "save" : false },
    "decomposition": [4, 3, 2], /* the product is a number of MPI processes */
    "tolerance" : 1e-9,
    "max_iterations" : 19
  },
  "report" : {
    "display" : "pressure", /* saturation | pressure | permeability | velem | phases */
    "invasion_percolation" : true, /* true */
    "occupancy_images": false,
    "capillary_pressure_sw_step": 0.075, /* 0.05 */
    "relative_permeability_sw_step": 0.05 /* 0.075 */
  }
}
```

11. Save the output `ESC + :wq` and run xpm from the xpm base directory `./xpm [YOUR_RELATIVE_XPM_PATH]/tutorials/tutorial5/config_tutorial5_micro.json`. xpm will then extract the macro network using pnextract and then compute the total poro, perm, and rel perm using xpm.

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
  total porosity: 30.89%

connectivity (isolated components)... done
  eff. porosity: 30.79%
  macro: 1,536
  darcy: 9,824,793

matrix
  decompose 24 (4, 3, 2) procs... done
  input build... done
  input store [892 MB]... done
  solve hypre MPI... done 22s
  inlet perm: 0.486410 mD
  outlet perm: 0.484712 mD
  residual: 1.002e-08, iterations: 19

3D faces... done 0s

graph... done 1s
  9,826,330 vertices
  29,193,802 edges

full decremental connectivity... (async)

ph1 | hash: b4b67a7ce349faf7 | store: 0 s, solve: 5 s
ph0 | hash: 928ad3cf779b41bd | store: 9 s, solve: 21 s
ph1 | hash: bbcaf1f90b615580 | store: 0 s, solve: 5 s
ph0 | hash: c6ab6c7c47e74aa8 | store: 9 s, solve: 21 s
ph1 | hash: eb4fef1b9e623885 | store: 0 s, solve: 5 s
ph0 | hash: aedde2636dc95906 | store: 7 s, solve: 20 s
ph1 | hash: e904dbcc276b44e9 | store: 3 s, solve: 15 s
ph0 | hash: 4f9a1374595910aa | store: 7 s, solve: 20 s
ph1 | hash: 400547f9ac8b3592 | store: 3 s, solve: 13 s
ph0 | hash: 9c7018184df5d1b3 | store: 4 s, solve: 13 s
ph1 | hash: 7bda050faf079d61 | store: 3 s, solve: 13 s
ph0 | hash: 69a214e5ae6c8fc2 | store: 5 s, solve: 13 s
ph1 | hash: fe2fad3c274a3e33 | store: 4 s, solve: 14 s
ph0 | hash: e7acb2f15d716c64 | store: 3 s, solve: 12 s
ph1 | hash: 23e7749f1b10a627 | store: 2 s, solve: 13 s
ph0 | hash: 9ca423d2714ffb78 | store: 3 s, solve: 13 s
ph1 | hash: 7c91f11e6325642b | store: 3 s, solve: 17 s
ph0 | hash: 33b0323156ece384 | store: 2 s, solve: 13 s
ph1 | hash: c7f3c97cb728fc78 | store: 10 s, solve: 21 s
ph0 | hash: 4a52e0c0f622c207 | store: 3 s, solve: 11 s
ph1 | hash: 0ca22153c1ad3c5d | store: 7 s, solve: 22 s
ph0 | hash: 8fdd761490defdc0 | store: 2 s, solve: 11 s

euler tour... done 4s

ph0 | hash: a49267290c01cc11 | store: 4 s, solve: 11 s
ph1 | hash: 28da1d25409e91d6 | store: 9 s, solve: 22 s
ph0 | hash: c6f897bfb88b1628 | store: 3 s, solve: 11 s
ph1 | hash: c660df0d2d32d52c | store: 3 s, solve: 15 s
ph0 | hash: 05dbe6ed62da39e1 | store: 5 s, solve: 21 s
ph1 | hash: 5932cf3db770fb2b | store: 0 s, solve: 6 s
ph0 | hash: cccf4f5fafec21fc | store: 8 s, solve: 17 s
ph1 | hash: a1fc03ab7646fb03 | store: 0 s, solve: 5 s
ph0 | hash: f6110d8324054d53 | store: 7 s, solve: 20 s

done (invasion percolation)
```
You should see something like this for the visualisation:

<img width="1352" alt="Screenshot 2024-07-18 at 09 07 10" src="https://github.com/user-attachments/assets/1421d9b4-4bf5-48e7-bb7f-756f59b70476">

The relative permeability and capillary pressure curves can be extracted by right clicking on the graphs or rerunning with the -G flag where the results will be printed in the results directory. 

![Tutorial5screenshots](https://github.com/user-attachments/assets/b7a1351a-744e-4cae-9ec7-8447f36e5ffb)
![Tutorial5relperm](https://github.com/user-attachments/assets/ccbb816a-f1a7-441f-8112-f9e75a0c979b)
