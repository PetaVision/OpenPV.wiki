This page describes how to change a params file now that the
adaptive time scale routine has been split out from HyPerCol
and put into its own probe (currently in the develop branch).

If `dtAdaptController` in the HyPerCol is NULL, all you need
to do is make sure that all the obsolete parameters have been
removed from HyPerCol.  They are, `dtAdaptController`, `dtAdaptFlag`,
`dtAdaptTriggerLayerName`, `dtAdaptTriggerOffset`, `dtScaleMax`,
`dtScaleMax2`, `dtScaleMin`, `dtMinToleratedTimeScale`, `dtChangeMax`,
and `dtChangeMin`, `writeTimescales`, and `writeTimeScaleFieldnames`.

If `dtAdaptController` is not null and points to a probe,
you will need to create a new AdaptiveTimeScaleProbe, and
give it the following parameters:

* `targetName` is the name of the probe named in the HyPerCol
dtAdaptController parameter. This parameter is required.
* `probeOutputFile` is the path to the file that contains
the information that used to be printed to HyPerCol_timescales.txt.
Relative paths are relative to the outputPath directory.  Default is null,
in which case the information is printed to standard output.
* `triggerLayerName` is the name of the layer named in the HyPerCol
dtAdaptTriggerLayerName parameter.  Default is null, in which case
there is no triggering.
* `triggerOffset` is the dtAdaptTriggerOffset parameter from HyPerCol.
It is only read if triggerLayerName is set.  Default is 0.
* `baseMax` is the HyPerCol dtScaleMax parameter.  Default is 1.
* `baseMin` is the HyPerCol dtScaleMin parameter.  Default is 1.
* `dtMinToleratedTimeScale` is the HyPerCol parameter of the same name.  Default is 0.0001.
* `tauFactor` is the HyPerCol dtChangeMax parameter.  Default is 1.
* `growthFactor` is the HyPerCol dtChangeMin parameter.  Default is 1.
* `writeTimeScales` is the HyPerCol writeTimescales flag.  Default is true.
* `writeTimeScaleFieldnames` is the HyPerCol flag of the same name.  Default is true.

Finally, add the parameter `adaptiveTimeScaleProbe`, with the name of the new AdaptiveTimeScaleProbe,
to each HyPerLCALayer, MomentumLCALayer and ISTALayer in the column.

For example, if the old params file has
~~~~~~~~
HyPerCol "column" = {
   nx = 60;
   ny = 60;
   nbatch = 1;
   dt = 1.0;
   dtAdaptController = "TotalEnergyProbe";
   useAdaptMethodExp1stOrder = true;
   dtScaleMax = 5;
   dtScaleMin = 0.125;
   dtChangeMax = 0.05;
   dtChangeMin = 0;
   dtMinToleratedTimeScale = 0.0001;
   writeTimescales = true;
   randomSeed = 1234567890;
   startTime = 0.0;
   stopTime = 10.0;
   progressInterval = 1.0;
   errorOnNotANumber = false;
   writeProgressToErr = false;
   verifyWrites = true;
   outputPath = "output/";
   printParamsFilename = "pv.params";
   initializeFromCheckpointDir = "";
   checkpointWrite = true;
   checkpointWriteDir = "checkpoints";
   checkpointWriteTriggerMode = "step";
   checkpointWriteStepInterval = 1;
   deleteOlderCheckpoints = false;
   suppressNonplasticCheckpoints = false;
   checkpointIndexWidth = -1;
};
...
HyPerLCALayer "V1" = {
    nxScale                             = 0.5;
    nyScale                             = 0.5;
    nf                                  = 32;
    phase                               = 2;
    mirrorBCflag                        = false;
    valueBC                             = 0;
    InitVType                           = "UniformRandomV";
    minV                                = -1;
    maxV                                = 0.1;
    triggerLayerName                    = NULL;
    writeStep                           = 1;
    initialWriteTime                    = 0; // 1.44e+06;
    sparseLayer                         = true;
    writeSparseValues                   = true;
    updateGpu                           = false;
    VThresh                             = 0.025;
    AMin                                = 0;
    AMax                                = infinity;
    AShift                              = 0;
    VWidth                              = 0.025;
    clearGSynInterval                   = 0;
    timeConstantTau                     = 100;
    selfInteract                        = true;
};
~~~~~~~~
then the new params file should have
~~~~~~~~
HyPerCol "column" = {
   nx = 60;
   ny = 60;
   nbatch = 1;
   dt = 1.0;
   randomSeed = 1234567890;
   startTime = 0.0;
   stopTime = 10.0;
   progressInterval = 1.0;
   errorOnNotANumber = false;
   writeProgressToErr = false;
   verifyWrites = true;
   outputPath = "output/";
   printParamsFilename = "pv.params";
   initializeFromCheckpointDir = "";
   checkpointWrite = true;
   checkpointWriteDir = "checkpoints";
   checkpointWriteTriggerMode = "step";
   checkpointWriteStepInterval = 1;
   deleteOlderCheckpoints = false;
   suppressNonplasticCheckpoints = false;
   checkpointIndexWidth = -1;
};
...
HyPerLCALayer "V1" = {
    nxScale                             = 0.5;
    nyScale                             = 0.5;
    nf                                  = 32;
    phase                               = 2;
    mirrorBCflag                        = false;
    valueBC                             = 0;
    InitVType                           = "UniformRandomV";
    minV                                = -1;
    maxV                                = 0.1;
    triggerLayerName                    = NULL;
    writeStep                           = 1;
    initialWriteTime                    = 0; // 1.44e+06;
    sparseLayer                         = true;
    writeSparseValues                   = true;
    updateGpu                           = false;
    VThresh                             = 0.025;
    AMin                                = 0;
    AMax                                = infinity;
    AShift                              = 0;
    VWidth                              = 0.025;
    clearGSynInterval                   = 0;
    timeConstantTau                     = 100;
    selfInteract                        = true;
    adaptiveTimeScaleProbe              = "AdaptiveTimeScales";
};
...
AdaptiveTimeScaleProbe "AdaptiveTimeScales" = {
   targetName = "TotalEnergyProbe";
   probeOutputFile = "AdaptiveTimeScales.txt";
   baseMax = 5; // formerly dtScaleMax
   baseMin = 0.125; // formerly dtScaleMin
   tauFactor = 0.05; // formerly dtChangeMax
   growthFactor = 0; // formerly dtChangeMin
   dtMinToleratedTimeScale = 0.0001;
   writeTimeScales = true; // formerly writeTimescales
};
~~~~~~~~
