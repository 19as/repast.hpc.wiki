Welcome to the repast.hpc wiki!

Build in Windows

# Install MS MPI:
https://www.microsoft.com/en-us/download/Details.aspx?id=2800
https://www.microsoft.com/en-us/download/details.aspx?id=54607

# Compile Boost
Run prompt x64 for vs 2015
C:\boost_1_63_0>.\b2.exe install --build-type=complete --with-serialization --with-system --with-filesystem --with-mpi variant=debug,release link=static,shared threading=multi runtime-link=shared -q

# Compile CURL
standart with CMake

# NetCDF
http://www.unidata.ucar.edu/downloads/netcdf/ftp/netCDF4.4.1.1-NC4-DAP-64.exe 


