#Welcome to the mapper wiki!

Originally written by Daniel Müllner and Aravindakshan Babu, the goal of this repository is to provide a platform for updates and new features. The original version is located at http://danifold.net/mapper/index.html

##Installation
If you are on the University of Iowa CSG machines, [click here](https://github.com/timothy-mcroy/mapper/wiki/CSG-Machine-setup)

Tested on Ubuntu 14.10

`sudo apt-get install python-numpy python-scipy python-matplotlib python-wxtools  python-opengl graphviz libboost-all-dev git`

`git clone https://github.com/timothy-mcroy/mapper/`

`cd mapper/cmappertools`

`python setup.py install --user`

`cd ../..`

`wget https://pypi.python.org/packages/source/f/fastcluster/fastcluster-1.1.13.tar.gz`

`tar -xf fastcluster-1.1.13.tar.gz`

`cd fastcluster-1.1.13`

`python setup.py install --user`

`cd ..`

`rm fastcluster-1.1.13.tar.gz`

`rm -r fastcluster-1.1.13/`



Please note that in Fedora, the yum packages do not have all of the necessary wx_backends included