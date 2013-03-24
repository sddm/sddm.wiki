    UBUNTU 12.10 mini install guide. There may be dependencies lacking.

    // SDDM -- Simple Desktop Display Manager
    // Install with QT5
    // (*) means this is in addition of basic recommended development 
    packages

    sudo apt-add-repository ppa:canonical-qt5-edgers/qt5-proper
    sudo apt-get update
    sudo apt-get upgrade
    *sudo apt-get install libpam0g-dev libqtbase5-dev qtbase5-dev-tools 
    qtdeclarative5-private-dev qtdeclarative5-qtquick2-plugin

    // Check that Qt5 is being used in case you have Qt4
    qmake --version
    // If it isn't : sudo apt-get install qt5-default

    git clone https://github.com/sddm/sddm.git
    cd sddm

    // At this point, you might want to read "./docs/INSTALL.md"

    mkdir build
    cd build
    cmake -DUSE_QT5=TRUE
    make
    sudo make install /OR/ sudo checkinstall --pkgname=sddm 
    --pkgversion=0.1.0-$(date +%Y%m%d)-git --deldoc=yes --fstrans=no 
    --backup=no -y
