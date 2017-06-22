#Introduction
This tutorial will walk you through implementing our modified LCA algorithm in OpenPV. You will learn a dictionary
from the CIFAR dataset, and run analysis code on the output of the simulation.

This tutorial assumes you have OpenPV and all dependencies downloaded and built with the CUDA, CUDNN, and OpenMP flags on. For further information on installation, please refer to:
- [AWS Installation](https://github.com/PetaVision/OpenPV/wiki/AWS-Installation)
- [Ubuntu Installation](https://github.com/PetaVision/OpenPV/wiki/Ubuntu-Installation)
- [MacOS Installation](https://github.com/PetaVision/OpenPV/wiki/MacOS-Installation)
- [Building OpenPV](Building-and-Executing-PetaVision)

All files referenced from this tutorial are available on the [repository](https://github.com/PetaVision/OpenPV/tree/master/tutorials/LCACifar).

#Overview
The topics of this tutorial will cover
- [1.](#1-sparse-coding-and-locally-competitive-algorithms) A quick overview of the algorithm
- [2.](#2-run-setup) Setting up the run via parameter files
- [3.](#3-learning-basis-vectors) Learning a set of basis vectors from the [CIFAR](http://www.cs.toronto.edu/~kriz/cifar.html) dataset
- [4.](#4-analysis) Analysis of the output

# 1. Sparse Coding and Locally Competitive Algorithms

![](http://imgur.com/5lU2lV5.png)

Natural scenes can be decomposed into basic image primitives using sparse coding (Olshausen, Field, 1996). A patch of an image can be represented as a weighted (_T(u)_) linear sum of a set of feature vectors (ɸ). There exists an infinite number of ways to reconstruct the image patch. However, sparse coding restricts the network by limiting the number of feature vectors that can be used to reconstruct this patch. The sparse coding energy function describes a tradeoff between the number of active elements and reconstruction fidelity, controlled by a free parameter λ. Minimizing the energy function with respect to ɸ generates a code that creates a faithful reconstruction of the image using as few feature vectors as possible. These feature vectors (ɸ) can be learned using a Hebbian weight update rule. For images of natural scenes, these feature vectors are Gabor-like edge detector filters or shading elements (in the case of non-whitened inputs).

![](http://i.imgur.com/x3kGwGW.png)

The Locally Competitive Algorithm (LCA) (Rozell et al., 2008) is a dynamical sparse solver. The big advantage of such a model is that all computations are local, allowing for the algorithm to be massively parallelizable. Here, the residual is the difference between the input and the reconstruction. This in turn drives the thresholded activations _u_, changing the reconstruction to better explain the input. These dynamics converge to create a sparse representation of the input. Updates to ɸ are done via a Hebbian learning rule between the residual and the V1 layers.

# 2. Run Setup
First, get the CIFAR dataset from the [CIFAR website](http://www.cs.toronto.edu/~kriz/cifar.html), or enter the following commands in terminal to get the dataset.

````````````````````````````bash
$ cd OpenPV/tutorials/LCACifar
$ wget "http://www.cs.toronto.edu/~kriz/cifar-10-matlab.tar.gz"
$ tar -zxvf cifar-10-matlab.tar.gz
````````````````````````````

The script extractCIFAR will extract the CIFAR images from the MATLAB .mat files.

`````````````````````````````bash
cd scripts
octave extractCIFAR.m
cd ../

`````````````````````````````

extractCIFAR takes several minutes.  It creates folders named by each dataset, all the images in each
dataset, and corresponding text files listing all the image paths each dataset. Finally, the script concatenates all of the image paths into a file called _mixed_cifar.txt_.

The full parameter file for our CIFAR run can be found [here](https://github.com/PetaVision/OpenPV/blob/master/tutorials/LCACifar/input/LCA_Cifar.lua). The most relevant parameters of the model are set at the top, with documentation on what each parameter does. Change various paths as necessary. The rest of these parameters are already tuned for this tutorial.

To generate a OpenPV friendly parameter file: 
`````````````````bash
cd input
lua LCA_Cifar.lua > LCA_CIFAR.params
`````````````````

To view the block diagram of the parameter file, run the draw tool.
`````````````````bash
../../../python/draw -l -p LCA_CIFAR.params
`````````````````

The visualization of the parameter file should look like so.

![](https://raw.githubusercontent.com/PetaVision/OpenPV/master/tutorials/LCACifar/input/LCA_Cifar.png)

 - `Input` takes images from 'mixed_cifar.txt', normalizes luminance, and passes its values to `InputError` on the positive channel, where the values are simply copied over.  
 - `InputError` computes the difference between the input and the reconstruction from `InputRecon`, which drives the minimization of the sparse coding energy function in `V1`.
 - The connection from `V1` to `InputError` is a plastic connection that uses a Hebbian learning rule to update weights in the direction of the gradient. 

## 2.1 Parameter files
Lua allows for some abstraction of an OpenPV params file. The generated parameter file is verbose, and contains:
1) one column (a container for the network where network-level parameters are specified) 
2) layers (Perform computations)
3) connections (Communicate information and perform transformations between layers)
4) probes (record and save variables from the cost function - energy, reconstruction error, sparsity, etc)
This section is optional, and goes into details of various parameters of the generated parameter file.

### 2.1.1 HyPerCol

The column is the outermost wrapper of the simulation; all the layers are proportional to the column. The column sets up a bunch of key simulation details such as how long to run, where to save files, how frequently and where to checkpoint, and adaptive time-step parameters.
Here are a few of the important ones:

HyPerCol Parameter         |  Description
---------------------------|--------------------------------------------------------------------
`startTime`                |  sets where experiment starts; usually 0
`stopTime`                 |  sets how long to run experiment; (start - stop)/dt = number of timesteps
`dt`                       |  length of timestep; modulations possible with adaptive timestep 
`outputPath`               |  sets directory path for experiment output
`nx`                       |  x-dimensions of column; typically match to input image size
`ny`                       |  y-dimensions of column; typically match to input image size
`checkpointWriteDir`       |  sets directory path for experiment checkpoints; usually output/Checkpoints
`dtAdaptFlag`              |  tells OpenPV to use the adaptive timestep parameters for normalized error layers
useAdaptMethodExp1stOrder  |  flag that enables first order exponential adaptation scheme
dtAdaptController          |  uses a probe to control adaptation, in this case `V1EnergyProbe` (probes the energy of the network) 
dtAdaptTriggerLayerName    |  uses a layer to trigger the reset of adaptation (in this case, when an new image is presented)
dtScaleMax                 |  minimum value for the maximum time scale, regardless of tau_effective
dtScaleMin                 |  default time scale to use after image flips or when energy is moving away from desired path
dtChangeMax                |  determines fraction of tau_effective to which to set the time step, can be a small percentage as tau_eff can be huge
dtChangeMin                |  percentage increase in the maximum allowed time scale whenever the time scale equals the current maximum
dtMinToleratedTimeScale    |  maximum tolerated error 

For more details on the HyPerCol please read the documentation: [HyPerCol Parameters](http://petavision.github.io/doxygen/classPV_1_1HyPerCol.html#member-group)

### 2.1.2 HyPerLayer

The layers are where the neurons are contained and their dynamics described. You can set up layers that convolve inputs, have self-self interactions, or even just copy the layer properties or activities of one layer to another and more. All layers are subclassed from HyPerLayer and you can read about their individual properties by following some of the Doxygen documentation.

Some important parameters to notice are nxScale, nyScale and nf since they set up physical dimensions of the layer. phase and displayPeriod describe some of the temporal dynamics of the layer.  Most layers have their own unique properties that you can explore further on your own.  For now this is a good snapshot. The table below summarizes the types of layers we use and roles in this experiment:
        
Layer Class               |   "Name"           |  Description
--------------------------|--------------------|------------------------------------------------
`Movie`                   | `"Input"`          | loads image from inputPath
`ANNLayer`                | `"InputError"`     | computes residual error between Input and V1
`HyPerLCALayer`           | `"V1"`             | codes a sparse representation of Input using LCA
`ANNLayer`                | `"InputRecon"`     | reconstruction of input, feeds back into error


Let's look more closely at some more of the layer parameters: displayPeriod, writeStep, triggerFlag, and phase. Movie has a parameter 'displayPeriod' that sets the number of  timesteps an image is shown. We then typically set the writeStep and initialWriteTime to be some integer interval of displayPeriod, but this isn't necessary. For example if you want to see what the sparse reconstruction looks like while the same image is being shown to Movie, you can change the writeStep for "InputRecon" to 1 (just note that your output file will get very large very quickly so you may want change the stopTime to a smaller value if you want this sort of visualization).

writeStep determines how frequently OpenPV outputs to the .pvp file (this is the unique binary format used for
OpenPV). The triggerFlag specifies when a layer will update its activities. The default behavior is to update every time step. For example, the MomentumConn `V1ToInputError` has triggerLayerName = "Input".  This means that the connection will only update its weights when `Input` presents a new image.  

Normally, we would like to view the reconstruction after converging on a sparse approximation. This is where phase comes in. Phase determines the order of layers to update at a given timestep. In this tutorial, the phases are fairly straightforward, however there might be cases when a different behavior is desired. 

Layer Class               |  "Name"        |  Phase
--------------------------|----------------|------------
`Movie`                   | `"Input"`      |    0
`ANNLayer`                | `"InputError"` |    1
`HyPerLCALayer`           | `"V1"`         |    2
`ANNLayer`                | `"InputRecon"` |    3

For more details on the HyPerLayer parameters please read the documentation: [HyPerLayer Parameters](http://petavision.github.io/doxygen/classPV_1_1HyPerLayer.html#member-group)

### 2.1.3 HyPerConn
        
The connections connect neurons to other neurons in different layers. Similar to layers, connections are all subclassed from their base class HyPerConn. Connections can learn weights, transform, and scale data from one layer to another. 

Connections in OpenPV are always described in terms of their pre and postLayerName, their channel code, and their patch size (or receptive field). We use a naming convention of `[PreLayerName]To[PostLayerName]` but it is not required if you explicitly define the pre and post layer. 
        
The `channelCode` value determines if the connection is excitatory (0), inhibitory (1), or passive (-1).  In a typical ANN layer, we subtract the input of the inhibitory channel from the excitatory channel. Passive does not actually deliver any data to the post layer, but is useful when you want a connection to only learn weights.

Patch size is determined by the nxp, nyp, and nfp parameters.  Restrictions on how you can set these values are explained in detail in [Patch Size and Margin Width Requirements].
        
The following table summarizes the types of connections that are used and their
roles in this experiment:

Connection Class    |  "Name"          |   Description
--------------------|------------------|-------------------------------------------
`RescaleConn`       | `"InputToError"` | Copies and scales the input to the error layer
`TransposeConn`     | `"ErrorToV1"`    | Transposes (flips pre/post) the V1ToError weights
`MomentumConn`      | `"V1ToError"`    | A learning connection that uses a momentum learning rate
`CloneConn`         | `"V1ToRecon"`    | Clones V1toError weights to send to reconstruction
`IdentConn`         | `"ReconToError"` | Copies the reconstruction activities to the error layers negative channel

For more details on the HyPerConn parameters please read the documentation: [HyPerConn Parameters](http://petavision.github.io/doxygen/classPV_1_1HyPerConn.html#member-group)

# 3. Learning a Dictionary

After generating the OpenPV parameter file, we can now start the run. Here we use one of the system test executables (_BasicSystemTest_) to run the model (Later releases will have a dedicated executable).

There are several ways to run in parallel. As the CIFAR dataset is small, model parallelism (where we split the image up) will not be an optimal way to parallelize. Instead, we will use data parallelism. We will run with a batch size (nbatch in the parameter file) of 32 onto 4 MPI processes, making each MPI process run with 8 batches each. With a -t of 2, the run will use 4 cores with 2 threads per core (8 hyper-threaded cores). Make sure you have compiled _BasicSystemTests_ in Release mode. You can modify np, batchwidth, and t in the command to match your systems architecture. The nbatch parameter in the params file specifies how many frames are used for a weight update, and how many frames will be loaded into GPU memory at once (if you are using CUDA). These frames will be distributed according to batchwidth and number of mpi processes at runtime. 

To run the network (assuming you are still in the input directory of the LCACifar directory, and OpenPV is built in a directory 'build' in the parent directory of the OpenPV repository):
``````````````````````````````bash
mpirun -np 4 ../../../../build/tests/BasicSystemTest/Release/BasicSystemTest -p LCA_Cifar.params -batchwidth 4 -l ../CifarRun.log -t 2
``````````````````````````````

The following is a list of typical run-time arguments that the toolbox accepts.

Run-time flag            |       Description
-------------------------|--------------------------------------------------------------
-p [/path/to/pv.params]  | Point OpenPV to your desired params file
-t [number]              | Declare number of CPU threads OpenPV should use
-c [/path/to/Checkpoint] | Load weights and activities from the Checkpoint folder listed. Use colon seperated values for loading multiple batchwidths, e.g. -c checkpoint1/batchsweep_00:checkpoint2/batchsweep_01
-d [number]              | Declare which GPU to use at an index; not essential, as it is automatically determined
-l [/path/to/log.txt]    | OpenPV will write out a log file to the path listed
-batchwidth [number]     | Specifies how to split up nbatch in data parallelism
-rows [number]           | Specifies the number of rows to split up the model in model parallelism
-columns [number]        | Specifies the number of columns to split up the model in model parallelism
    
This run will take some time to finish depending on your architecture, but you can analyze the simulation as it's running.

# 4. Analysis

OpenPV writes its output to binary '.pvp' files, and the output of probes to text files. OpenPV has tools for reading these data structures into MATLAB/Octave or Python. 

In your output directory you should see a list of batch directories and a checkpoint folder. Here, each batch MPI process will write to its own output directory. In an individual batch folder, you will find the following files:

File or Folder/           |   Description
--------------------------|-----------------------------------------------------------------
`*.pvp`                   | All groups of the parameter file that has a writestep should be printed to a pvp file.
`*_timescales.txt`        | Log of Error layer timescales
`V1EnergyProbe.txt`       | Log of the LCA energy (loss) values
`*.log`                   | Generated from -l flag
`pv.params`               | OpenPV generated params file; removes all the comments; preferred for drawing diagrams
`pv.params.lua`           | OpenPV generated base lua file.
`timestamps/`             | Files generated from the Movie layer to specify what image was read when

Depending on how long you ran your experiment for and how frequently you set writeStep, the size of your .pvp files can range from kB to gB.  

Navigate to one of the checkpoints, and you will see a subdirectory structure similar to the output director. Located in this folder is saved state information of the simulation run, allowing users to continue a run from a checkpoint using the -c flag in the command line arguments. Furthermore, timers.txt shows useful timing information to see where the computational bottleneck is.

## 4.1 Reading PVP Files

We provide basic tools for reading various types of .pvp files in both MATLAB/Octave and Python. In this tutorial, we will be using the octave tools for analysis. As a simple analysis case, lets view the original image and reconstruction.

Navigate to your output folder.
````````````````bash
cd OpenPV/tutorials/LCACifar/output/batchsweep_00
octave
````````````````

In Octave, add OpenPV's utilities to the Octave path and read the data from the original image and reconstruction pvp files.
````````````````matlab
addpath('../../../../mlab/util/')
[inputData, inputHdr] = readpvpfile('Input_0.pvp');
[reconData, reconHdr] = readpvpfile('InputRecon_0.pvp');
````````````````

If we take a look at the header, we can find various information about the file that is useful for analysis scripts.
````````````````matlab
inputHdr
% inputHdr =
%  scalar structure containing the fields:
%    headersize =  80
%    numparams =  20
%    filetype =  4
%    nx =  32
%    ny =  32
%    nf =  3
%    numrecords =  1
%    recordsize =  3072
%    datasize =  4
%    datatype =  3
%    nxprocs =  1
%    nyprocs =  1
%    nxGlobal =  32
%    nyGlobal =  32
%    kx0 = 0
%    ky0 = 0
%    nbatch =  8
%    nbands =  1200
%    time = 0
````````````````

Note that your header may look a little different, specifically, your nbands (number of frames) may be bigger or smaller than that shown here, depending on how far along your run has gotten. Lets take a look at the data structure.

`````````````````matlab
size(inputData)
% ans =
%   1200    1
inputData{10}.time
% ans =  8000
size(inputData{10}.values)
% ans =
%   32   32    3
````````````````

As you can see, inputData contains a cell array of the number of total frames. Each element contains a timestamp and the data. Note how the size of the data structure matches that of the header. Lets see what the images look like.

````````````````matlab
% Extract, contrast stretch, and transpose image, as PV stores values as [x, y, f], and matlab is expecting [y, x, f]
inputImage = (permute(imadjust(inputData{1}.values, [min(inputData{1}.values(:)), max(inputData{1}.values(:))]), [2,1,3]));
reconImage = (permute(imadjust(reconData{1}.values, [min(reconData{1}.values(:)), max(reconData{1}.values(:))]), [2,1,3]));
concatenated = imresize(horzcat(inputImage, reconImage), 2);
% Plot Images
figure;
imshow(concatenated);
````````````````

As you should be able to see, the reconstruction looks similar to the original image, but since we only took the 1st inputImage from the run, the error is quite high (the weights have not yet started to learn). You can use a different frame index (inputData{n}) to look at different frames - up to nbands - which is the current number of frames in the pvp file.  

## 4.2 Run automated analysis script

There is an analysis script in _OpenPV/tutorials/LCACifar/scripts/analysis.m_ that plots various aspects of this models output automatically. To run the script:

```````````````bash
cd OpenPV/tutorials/LCACifar/scripts/
octave analysis.m
```````````````

This script will create several directories in the output folder specified at the top of the script. The script is set up to write to OpenPV/tutorials/LCACifar/output/batchsweep_00/.

Analysis Folder           |   Description
--------------------------|-----------------------------------------------------------------
nonSparse                 | Shows the reconstruction error in RMS, or std(error)/l2norm(input), read from output directory
Sparse                    | Shows sparsity values of V1, read from output directory
weights_movie             | Shows learned weights, read from checkpoint directories
Recons                    | Shows the original inputImage on top and the reconstructed inputImage on bottom, read from output directory


#Comments / Questions?

I hope you found this tutorial helpful. If you identify any errors and opportunities for improvement to this tutorial, please submit an [Issue](https://github.com/PetaVision/OpenPV/issues) on GitHub.
