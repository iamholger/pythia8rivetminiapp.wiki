Welcome to the pythia8rivetminiapp wiki!

We need rivet and dependencies:
`wget https://gitlab.com/hepcedar/rivetbootstrap/raw/3.1.0/rivet-bootstrap
chmod +x rivet-bootstrap
./rivet-bootstrap
`

Further, pythia8 is needed:
http://home.thep.lu.se/Pythia/

`
wget http://home.thep.lu.se/~torbjorn/pythia8/pythia8244.tgz
tar xzf pythia8244.tgz
./configure --with-hepmc=INSTALLPATHFROMRIVETBOOTSTRAP
make install
`

Compilation instruction for the actual code can be taken from build.sh in this repo.

We link to
* libYODA.so
* libRivet.so
* libpythia8.so
* libHepMC.so

To run the example, do
`./miniapp 0.68 0.98 0.335 10000 0 0`

The first three arguments are the parameters, allowed ranges give in square bracket.
(See http://home.thep.lu.se/~torbjorn/pythia81html/Fragmentation.html for details)

* StringZ:aLund    [0  , 2]
* StringZ:bLund    [0.2, 2]
* StringPT:sigma   [0  , 1]

The 4th argument is the number of events, N, to simulate. The uncertaintis roughly go as 1/sqrt(N).
Argument 5 is a verbosity switch, i.e. 0 or 1.
Argument 6 is a switch that writes a YODA histogram file to disk as "output.yoda" if set to 1.

