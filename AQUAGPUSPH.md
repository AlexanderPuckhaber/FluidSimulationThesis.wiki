# AQUAGPUSPH

### Description
Open source OpenCL implementation of SPH which has good performance.

### Links
[Paper](https://pdfs.semanticscholar.org/862c/c2c637dc02134804248ebb05d6e58716cf8a.pdf)

[Github](https://github.com/sanguinariojoe/aquagpusph)

[Website](http://canal.etsin.upm.es/aquagpusph/)

[Wiki](http://canal.etsin.upm.es/aquagpusph/wiki/index.php/Main_Page)

[Doxygen](http://canal.etsin.upm.es/aquagpusph/doc/doxygen/stable/index.html)

### Language(s)
C++, OpenCL

### Compilation Notes
Need to install a bunch of vtk packages (see make reference errors and apt-cache search for the packages) and also install libvtk5-dev and link /usr/lib/vtk-5.10/VTKConfig.cmake in CMakeCache.txt VTK_DIR:PATH=/usr/lib/vtk-5.10/VTKConfig.cmake 

### Build Status
Ubuntu, SUCCESS 2017.07.12

### Usage Notes
TODO: get examples to work as fast as advertised

### Code Notes
Not that many .cpp files, but some are long (1000+ lines). Seems to be good quality though.

### Tinkering Notes
TODO: Begin modifying code
