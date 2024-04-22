### 1. Setting up the Anaconda Environment with COMPAS FAB

#### Installation COMPAS FAB
    
    (base)  conda create -n rfab
    (base)  conda activate rfab

#### Installation of COMPAS FAB on Rhino from PyPI

    (rfab) python -m compas_rhino.print_python_path
    (rfab) /Users/username/.rhinocode/py39-rh8/python3.9 -m pip install compas compas_robots roslibpy pyserial
    (rfab) /Users/username/.rhinocode/py39-rh8/python3.9 -m pip install --no-deps compas_fab

### 2. Installation of Dependencies


#### Cloning the Course Repositories

Create a workspace directory:

C:\Users\YOUR_USERNAME\workspace

Then open GitHub Desktop and clone the following repositories into your workspace folder.

* [Robotic Fabrication in Architecture](https://github.com/dfab-teaching/robotic-fabrication-in-architecture) 
* [Assembly Information Model](https://github.com/augmentedfabricationlab/assembly_information_model)
* [UR Robot Simulation and Control](https://github.com/augmentedfabricationlab/ur_fabrication_control)


#### Making the Repositories Accessible in Rhino 8

Find the Rhino 8 Python executable by running the following in a terminal or command prompt:

    (rfab) python -m compas_rhino.print_python_path

Your Rhino 8 Python path should look something like this:

    /Users/username/.rhinocode/py39-rh8/python3.9 
    
Then you can pip install all dependencies using the file path of the Rhino 8 Python executable:

    (rfab) your_py39-rh8_path -m pip install your_filepath_to_assembly_information_model

    (rfab) your_py39-rh8_path -m pip install your_filepath_to_ur_fabrication_control

**Voilà!**
**You can now go to VS Code, Rhino or Grasshopper and run the example files!**
