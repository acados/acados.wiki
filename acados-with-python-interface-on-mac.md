Currently, casadi must be compiled from sources (with the same compiler as acados) to work on mac.

* Clone casadi

    `git clone https://github.com/casadi/casadi.git`

* Go for a short walk

* Checkout version 3.4.0
    
    `cd casadi`

    `git checkout 3.4.0`

* Build casadi from sources, with python interface:

    `mkdir build && cd build`

    `cmake -DWITH_SELFCONTAINED=ON -DWITH_PYTHON=ON -DWITH_PYTHON3=ON -DCMAKE_INSTALL_PREFIX=~/Desktop/tmp ..`

    `make -j 4 && make install`

* Go for a long walk

* Add casadi and acados install folders to your PYTHONPATH


