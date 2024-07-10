*** Note: this tutorial is still a WIP.

Here we show how to run xpm in single phase mode to calculate permeability on an image with 3 phases (pore, micropore, and solid). 

1. Navigate to the xpm image directory /xpm/build/Release/bin/images on your system. Here we must first uncompress the image we will use in this tutorial `tar -xf Est_3phase250cubed4micron.raw.tar.gz`. We can also view the image characteristics with `cat Est_3phase250cubed4micron.txt`. It is very important to note that in this image the pores are labelled with the value 0. This is mandatory in all xpm runs and all images must conform to this standard. 

```
Size: 250 250 250
res 4 mum
pore=0
solid=2
micropores=1
```

1. Navigate to the xpm directory ` cd [YOUR RELATIVE PATH]/xpm/build/Release/bin/tutorials/tutorial1` on your system. Here you will see a file called config_tutorial1.json. This is the config file we will use for running this simulation. 

2. Open the config file in your favourite text editor. `vi config_tutorial1.json`

3. 



