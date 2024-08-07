In this tutorial we will consider an image of carbonate rock that is segmented into five phases: pore, solid, and 3 phases of microporosity, where we will compute absolute permeability on the image. 

<img width="523" alt="Screenshot 2024-07-15 at 12 01 32" src="https://github.com/user-attachments/assets/0838caa3-117c-452c-9170-9525c7cdfc5c">

1. Navigate to the xpm image directory /xpm/build/Release/bin/files/images on your system. Here we must first uncompress the image we will use in this tutorial `tar -xf Est_5phase250cubed4micron.tar.gz`. We can also view the image characteristics with `cat Est_5phase250cubed4micron.txt` on linux or `type Est_5phase250cubed4micron.txt` on windows cmd. It is very important to note that in this image the pores (voids) are labelled with the value 0. The image is also an 8-bit raw format. These are mandatory in all xpm runs and all images must conform to this standard. Furthermore, we note that there are only 5 unique values in the image corresponding to the values of pore, 3 phases of micropore, and solid. The image must not contain any other values. 

```
Size: 250 250 250
res 4 mum
pore=0
solid=4
micropores=1-3
```

1. Navigate to the xpm tutorial 2 directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/files/tutorials/tutorial2` on your system. Here you will see a file called config_tutorial2.json. This is the config file we will use for running this simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial2.json` on linux or `notepad config_tutorial2.json` in windows cmd. The first section "image" is information about the image including where the image is located, its size, resolution, and value of the pores (voids) and solid phases. The path to the image is relative to the json config file. 
```json
{
  "image": {
    "path" : "../../images/Est_5phase250cubed4micron",
    "size" : [250, 250, 250],
    "resolution": 4e-6,
    "phase": {
      "void" : 0, 
      "solid" : 4
    }  
```

3. The next section is where we define information about the microporous phase(s). In this case there are three microporous phases and their values are 1, 2, and 3. We assign porosity and permeability in mD for each phase. These values can either be assigned from prior knowledge or calculated from higher resolution images of the microporous phase. This workflow will be covered in detail in later tutorials. For now we will assume this data is known. 
```json
 "darcy": [
    { "value": 1, "poro": 0.419, "perm": 9.861493},
    { "value": 2, "poro": 0.319, "perm": 7.861493},
    { "value": 3, "poro": 0.219, "perm": 5.861493}
  ],
```

4. The next section is where we define the decomposition across multiple CPUs. In this example we are using a machine that has 24 CPUs. Make sure that the product of the three numbers equals the number of CPUs on your machine! 
```json
"solver" : {
    "decomposition": [4, 3, 2]
  },
```
5. The last section is where we set the display settings. As we are calculating absolute permeability on an image with multiple phases of microporosity we want to display either pressure or phases. If phases is used then permeability will not be calculated. Capillary pressure and relative permeability sw step are not used in single phase calculations, but are mandatory in the input file and can be ignored in this case. 
```json
  "report" : {
    "display" : "pressure"
  }
}
```

6. Save any changes you have made `ESC :wq` in linux or save and quit in windows. 

7. Navigate to the location of the xpm executable and run xpm as an administrator. `./xpm files/tutorials/tutorial2/config_tutorial2.json` in linux or `xpm files/tutorials/tutorial2/config_tutorial2.json` in windows. You will see that first it runs PNM extract, followed by the multi-scale permeability solver:
```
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
  total porosity: 30.54%

connectivity (isolated components)... done
  eff. porosity: 30.44%
  macro: 1,536
  darcy: 9,824,793

3D faces... done 0s
```
You should see something like this for the visualisation:

<img width="1380" alt="Screenshot 2024-07-10 at 16 04 56" src="https://github.com/dp-69/xpm/assets/42167513/51914f77-c181-4fd8-a08a-18a6ffaebf02">


As we are not running a multiphase simulation, the Pc and Kr curves will be blank.


