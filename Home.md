# Installation Instructions and Resources for the Skywater PDK
The following document outlines how to install a development enviroment for the Skywater PDK using Magic, xschem, and ngspice on linux. The instructions have been tested for an Ubuntu 21.04 Hirsute derived distribution (Pop!_OS 21.04). 



# Install

The following instructions walk through the needed steps to install, link and configure an environment for open sourced IC design.  

**NOTE:** all git links assume you have an SSH key set up. For more information about using SSH with git, please see [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

## Install Magic. 
For more information about Magic, please see [here.](http://www.opencircuitdesign.com/magic/index.html)
 1. Git clone the the repo
        ```
        git clone git@github.com:RTimothyEdwards/magic.git
        cd ./magic
        ```
 3. Check the configuration requirements by running the configure script. It will tell you what dependencies are missing. You can find the needed dependency install instructions [here](http://www.opencircuitdesign.com/magic/index.html).
        ```bash
        ./configure
        ```
        
    
 4. Compile the source code
    
    ```bash
    make
    ```
    
4. Install the code. You may need `sudo`. 
    
    ```bash
    make install
    ```
    
## Install Open-PDK. 
Open-PDK is a PDK management tool used to control pathing and dependencies. It’s mostly a collection of Bash Scripts. For more information on Open-PDK, please see [here](http://opencircuitdesign.com/open_pdks/).
1. Clone the repo
```bash
git clone git@github.com:RTimothyEdwards/open_pdks.git
cd ./open-pdks
```
        
2.  Configure the repository
- List configuration options. 
	```bash
	./configure --help
	```
            
 - The most important configuration is the `--enable-sky130-pdk` . There are two different options with this configuration. 
	 -  `--enable-sky130-pdk` With no path specified, the open_pdks will install the pdk to `.../open_pdks/sources/...` using all of the latest submodules and build the timings needed for them.
		- Further, this places all of the completed build files, configuration files and binaries in `/usr/local/share/pdk`.
	- `--enable-sky130-pdk=/path/to/pdk` With path specified.
		- This allows the user to have greater control over the placement, installation and versioning of the PDK. 
		- **WARNING:** there are many versions of the submodules and running `git submodule init --all` will pull all of them which will be incredibly large. 
		- The PDK will need to be installed manually in the desired path as follows:   
			```bash
			# git clone the repo
			git clone git@github.com:google/skywater-pdk.git
			cd skywater-pdk
                    
		    # set the submodules that are desired. 
		    git submodule init libraries/sky130_fd_io/latest
	        git submodule init libraries/sky130_fd_pr/latest
	        git submodule init libraries/sky130_fd_sc_hd/latest
	        git submodule init libraries/sky130_fd_sc_hvl/latest
	        git submodule init libraries/sky130_fd_pr_reram/latest # optional
	        git submodule init libraries/sky130_fd_sc_hdll/latest  # optional
	        git submodule init libraries/sky130_fd_sc_hs/latest    # optional
	        git submodule init libraries/sky130_fd_sc_ms/latest    # optional
		    git submodule init libraries/sky130_fd_sc_ls/latest    # optional
	        git submodule init libraries/sky130_fd_sc_lp/latest    # optional
	        git submodule update
                    
	        # build the timings
	        make timing
			```
                    
             - Below is a decent default configuration for what we need. This uses the default sky130 install location and configures the file structure for the E-Fabless standard. 
            
	            ```bash
	            ./configure --enable-sky130-pdk --with-ef-style=yes
	            ```
            
	3. Compile the configuration.
        
        ```bash
        make
        ```
        
	4. Install the configuration. You may need `sudo`.
        
        ```bash
        make install
        ```
        
## Link the PDK to Magic
1. Using the default Magic and PDK installation locations, the following command will created the needed symbolic link. If the installation was non-standard (such as specifying a path for `--enable-sky130-pdk=/path/to/pdk` than the linking will need to be modified. 
        
	```bash
    sudo ln -s /usr/local/share/pdk/sky130A/libs.tech/magic/* /usr/local/lib/magic/
	```
        
## Install xschem
1. Clone the repo
        
      ```bash
      git clone git@github.com:StefanSchippers/xschem.git
      ```
        
2. Configure the installation. The configure utility will check for all of the needed dependencies. A list of the needed dependencies can be found [here](http://repo.hu/projects/xschem/xschem_man/install_xschem.html). 
        
      ```bash
      cd xschem
      ./configure
      ```
        
3. Compile
        
      ```bash
      make
      ```
        
4. Install the xschem
        
      ```bash
      make install
      ```
        
## Install ngspice
1. Clone the repo
        
      ```bash
      git clone git@github.com:imr/ngspice.git
      cd ngspice
      ```
        
  2. Install the dependencies. 
        - Run the following command to list the needed dependencies
            
            ```bash
            ./autogen.sh --adms
            ```
            
            -  If needed, install autogen
                
                ```bash
                sudo apt install autogen
                ```
                
            - If needed, install flex
                
                ```bash
                sudo apt install flex
                ```
                
            -  If needed, install adms
                
             ```bash
             sudo apt install adms
             ```
                
            -  If needed, install libtool
                
             ```bash
             sudo apt install libtool
             ```
                
2. Create Release Directory
        
      ```bash
      mkdir release
      cd release
      ```
        
3. Configure Release. This creates the build configuration.
            
      ```bash
              ../configure --with-x --enable-xspice --disable-debug --enable-cider --with-readline=yes --enable-openmp --enable-adms
      ```
            
      -  If needed, install libreadline-dev
                
            ```bash
           sudo apt install libreadline-dev
          ```
                
4. Compile. Optionally, use 4 threads to reduce compile time.
        
      ```bash
      make -j4
     ```
        
5. Install ngspice. May need `sudo`.
        
      ```bash
      make install
     ```
        
6. Configure the correct model behavior
	- Create a `.spiceinit` file
        
        ```bash
        cd ~/.xschem/simulations
        touch .spiceinit
        ```
        
	- Configure the spice file. Use your editor of choice to enter the following line into `.spiceinit`
        
        ```bash
        set ngbehavior=hs
        ```
        

# Usage

## xschem

- xschem requires a configuration file `xschemrc` in order to function.
- When creating a new project, copy the default sky130A `xschemrc` file into the project with
    
    ```bash
    cp /usr/local/share/pdk/sky130A/libs.tech/xschemrc .
    ```
    This will create the proper links to use the Skywater models. 

## Magic

- Magic needs to know what technology to use. This can be defined either by starting magic with `magic -T sky130A` or going into options and selecting the technology.

# General Notes on Building and Installing things on Linux

- If a configurator states that a library is not installed, but only gives the file name that is missing (such as a header), use `apt-file` to find the correct package.
- For example, to find the package for the header file `readline/readline.h`, the following may be used.
    
    ```bash
    apt-file search readline/readline.h
    ```
    
- This will return: `libreadline-dev: /usr/include/readline/readline.h` . And then we can install the needed package with:
    
    ```bash
    sudo apt install libreadline-dev
    ```


# Useful Resources

[GitHub - google/skywater-pdk: Open source process design kit for usage with SkyWater Technology Foundry's 130nm node.](https://github.com/google/skywater-pdk)

[GitHub - RTimothyEdwards/open_pdks: PDK installer for open-source EDA tools and toolchains. Distributed with a setup for the Google/SkyWater 130nm process.](https://github.com/RTimothyEdwards/open_pdks)

[Device Details - SkyWater SKY130 PDK 0.0.0-331-gf70d8ca documentation](https://skywater-pdk.readthedocs.io/en/main/rules/device-details.html?highlight=bjt)

[Open_PDKs-1.0 Compile and Install Information Page](http://www.opencircuitdesign.com/open_pdks/install.html)

[Open Circuit Design](http://www.opencircuitdesign.com/)

[Magic VLSI](http://www.opencircuitdesign.com/magic/index.html)

[xschem](http://repo.hu/projects/xschem/xschem_man/xschem_man.html)

[ngspice install instructions](https://github.com/imr/ngspice/blob/master/INSTALL)
