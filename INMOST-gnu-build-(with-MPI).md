Firstly, make sure you have **GNU** C/C++,Fortran compilers and MPI wrappers installed (if you are in **INM RAS cluster**, then you should load **gnu** and **mpich** modules ```module load gnu7 && module load mpich/3.3.2```)
```
mpicc --version
mpicxx --version
mpifort --version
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
Then download and unzip **PETSc** (you may use direct link as well)
```
wget http://ftp.mcs.anl.gov/pub/petsc/release-snapshots/petsc-lite-3.5.2.tar.gz
tar zxf petsc-lite-3.5.2.tar.gz
```

After that configure and build **PETSc** source code with additional **ParMetis** support using **gnu** compilers
```
cd petsc-3.5.2
export PETSC_DIR="`pwd`"
export PETSC_ARCH=linux-gnu-release
./configure --with-cc=mpicc --with-cxx=mpicxx --with-fc=mpifort --download-f2cblaslapack --download-metis --download-parmetis --with-mpi=1 --with-shared-libraries=0 --with-debugging=0
make all
``` 

after that go to ```INMOST_ROOT```, make build directory and build **INMOST** with **MPI**, **ParMetis** and **PETSc** support using **gnu** compilers
```
cd "$INMOST_ROOT"
mkdir INMOST-gnu-build
cd INMOST-gnu-build
cmake -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx -DUSE_MPI=ON -DUSE_SOLVER_PETSC=ON -DUSE_PARTITIONER_PARMETIS=ON -DPARMETIS_DIR="$PETSC_DIR/$PETSC_ARCH" ../INMOST-src
make all
```
