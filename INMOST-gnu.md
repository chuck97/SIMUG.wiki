Firstly, make sure you have GNU C/C++,Fortran compilers and git installed
```
gcc --version
g++ --version
gfortran --version
git --version
```
If everything is all right you will have versions in terminal. Then make folder for INMOST compilation
```
mkdir inmost-gnu-build
cd INMOST-gnu-build
export INMOST_ROOT="`pwd`"
```
And clone INMOST github repository
```
git clone https://github.com/INMOST-DEV/INMOST.git INMOST-src
```
Then download and unzip PETSc (you may use direct link as well)
```
wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.5.2.tar.gz
tar zxf petsc-lite-3.5.2.tar.gz
```

After that configure and build PETSc source code with additional ParMetis support using gnu compilers (default compilers)

```
cd petsc-3.5.2
export PETSC_DIR="`pwd`"
export PETSC_ARCH=linux-gnu-release
./configure --with-cc=gcc --with-cxx=g++ --with-fc=gfortran --download-f2cblaslapack --download-metis --download-parmetis --with-mpi=1 --with-shared-libraries=0 --with-debugging=0
make all
``` 

after that go to ```[INMOST_ROOT]```, make build directory and build INMOST with MPI, ParMetis and PETSc support
```
cd ..
mkdir -p INMOST-gnu-build
cd INMOST-gnu-build
cmake -DUSE_MPI=ON -DUSE_AUTODIFF=ON -DUSE_SOLVER_PETSC=ON -DUSE_PARTITIONER_PARMETIS=ON -DPARMETIS_DIR="$PETSC_DIR/$PETSC_ARCH" ../INMOST-0.1
make all
```
