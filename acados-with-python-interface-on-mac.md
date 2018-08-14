Currently, casadi must be compiled from sources (with the same compiler as acados) to work on mac.

* Clone casadi
* Checkout version 3.4.0
* Build casadi from sources, with python interface:

    `mkdir build && cd build`

    `cmake -DWITH_SELFCONTAINED=ON -DWITH_PYTHON=ON -DWITH_PYTHON3=ON -DCMAKE_INSTALL_PREFIX=~/Desktop/tmp ..`

    `make -j 4 && make install`

* Add casadi and acados install folders to your PYTHONPATH



