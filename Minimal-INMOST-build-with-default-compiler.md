Firstly, make sure you have some c/c++ compiler 
```
cc --version
cpp --version
```
If everything is all right you will have versions in terminal. Then make folder for INMOST compilation
```
mkdir simple-inmost-intel-build
cd simple-INMOST-intel-build
```
And clone INMOST github repository
```
git clone https://github.com/INMOST-DEV/INMOST.git INMOST-src
```
After that make build directory and build minimal **INMOST** version
```
mkdir INMOST-default-build
cd INMOST-default-build
cmake -DUSE_MPI=OFF -DUSE_AUTODIFF=OFF ../INMOST-src
make all
```