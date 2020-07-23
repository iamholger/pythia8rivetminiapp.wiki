Welcome to the pythia8rivetminiapp wiki!

We need rivet and dependencies:

`wget https://gitlab.com/hepcedar/rivetbootstrap/raw/3.1.0/rivet-bootstrap`

`chmod +x rivet-bootstrap`

`./rivet-bootstrap`

The install path is "local" relative to the current directory. Let's call it
INSTALLPATHFROMRIVETBOOTSTRAP in the following.

Further, pythia8 is needed:
http://home.thep.lu.se/Pythia/

`wget http://home.thep.lu.se/~torbjorn/pythia8/pythia8244.tgz`

`tar xzf pythia8244.tgz`

`./configure --with-hepmc=INSTALLPATHFROMRIVETBOOTSTRAP`

`make install`


Compilation instruction for the actual code can be taken from build.sh in this repo.

We link to
* libYODA.so
* libRivet.so
* libpythia8.so
* libHepMC.so

We also need headers to Eigen3. Should be available on modern systems,
if not, go to http://eigen.tuxfamily.org/. Eigen is header only.

To update the environment, to
`source INSTALLPATHFROMRIVETBOOTSTRAP/rivetenv.sh`

To run the example, do
`./miniapp 0.68 0.98 0.335 10000 0 0`

The first three arguments are the parameters, allowed ranges are given in square brackets.
(See http://home.thep.lu.se/~torbjorn/pythia81html/Fragmentation.html for details)

* StringZ:aLund    [0  , 2]
* StringZ:bLund    [0.2, 2]
* StringPT:sigma   [0  , 1]

The 4th argument is the number of events, N, to simulate. The uncertaintis roughly go as 1/sqrt(N).
Argument 5 is a verbosity switch, i.e. 0 or 1.
Argument 6 is a switch that writes a YODA histogram file to disk as "output.yoda" if set to 1.
With rivet set up this file can be plotted with 
`rivet-mkhtml output.yoda --mc-errs`.

The return value of run is a 2d array of shape (2, nbins) where n bins is the total number
of bins. The first row are the bin values, the second row are the bin errors.

The experimentally measured counterpart are in datavals.txt in the repo. The format is the same.


## New output
The first two columns are identical to the output of the original miniapp, i.e. what we call MC and deltaMC.
Then we have four counters of which I think we only use the first two. They are the sum of weights, 
sum of weight^2, sum of weight*x and sum of weight*x^2.
The final two columns are important for normalisation and computing the area, they are binwidths and the scalefactors.

In short we have the following columns:

MC  deltaMC   sumW   sumW2   sumWX  sumWX2  xwidth    sf







