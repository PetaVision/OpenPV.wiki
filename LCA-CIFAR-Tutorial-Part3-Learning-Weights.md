## Introduction
This page is a continuation of the tutorial for using PetaVision and the
locally competitive algorithm (LCA) for sparse coding images.  The previous
page, using LCA to sparse code several images in parallel, is
[here](LCA-CIFAR-Tutorial-Part2-Parallel). On this page, we will see how to
make the weights learn as it processes images, in order to improve the sparse
coding. In the following, make sure that you are in the LCA-CIFAR-Tutorial
directory, inside the build directory, that you used in the single-image
tutorial. Also make sure that the environment variables `PV_SOURCEDIR` and
`PYTHONPATH` are defined as before:
````````````````bash
$ PV_SOURCEDIR=/path/to/source/OpenPV # change to the correct path on your system
$ export PV_SOURCEDIR
$ export PYTHONPATH="$PYTHONPATH":$PV_SOURCEDIR/python
````````````````

## 1. Specifying initial weights.

Recall that in Part 1 of the tutorial, we saw how to display the weights. There
are 128 weight patches, of size 8x8x3, which we arranged in a tableau 12
patches wide by 11 patches tall (with 4 blank spaces).

````````````````python
$ python
>>> import pvtools
>>> import matplotlib.pyplot
>>> matplotlib.interactive(True)
>>> weights_data = pvtools.readpvpfile("output_full_parallelism/LeakyIntegratorToInputError.pvp")
>>> weights_values = weights_data['values']
>>> weights = weights_data['values'][0, 0]
>>> wgts_display = pvtools.arrangedictionary(weights)
>>> wgts_display_8bit = numpy.uint8(wgts_display * 127.5 + 127.500001)
>>> matplotlib.pyplot.clf()
>>> matplotlib.pyplot.imshow(wgts_display_8bit)
````````````````
The weights are mostly zero, shown by medium gray, with a few random weights
initialized to nonzero values. We have seen that it is possible to create a
sparse coding of an image with these weights, but that the reconstruction error
is noticeable. With a better choice of weights, we could achieve both a sparser
and more accurate reconstruction. Rather than try to choose the best weights _a
priori_, we can have the system learn better weights by performing sparse
coding on an image (or a batch of images) and then nudging the weights in a
direction that improves the sparse coding. By doing this over enough images to
form a representative sample, we can learn weights that are adapted to the
image space.
