WOWNERO build on ubuntu 16.04

https://github.com/wownero/wownero

# 디펜던시
`$ sudo apt-get install build-essential cmake pkg-config libboost-all-dev libssl-dev libzmq3-dev libunbound-dev libsodium-dev libminiupnpc-dev libunwind8-dev liblzma-dev libreadline6-dev libldns-dev libexpat1-dev libgtest-dev doxygen graphviz `

# 클론
`$ git clone --recursive https://github.com/wownero/wownero.git`  
`$ cd wownero && git submodule init && git submodule update`  

# 빌드
`$ make`

***

# GUI
https://github.com/wownero/wownero-gui

# 클론
`$ git clone https://github.com/wownero/wownero-gui.git`

# 모네로 디펜던시
`$ sudo apt install build-essential cmake libboost-all-dev miniupnpc libunbound-dev graphviz doxygen libunwind8-dev pkg-config libssl-dev libzmq3-dev`

# GUI 디펜던시
`$ sudo apt install qtbase5-dev qt5-default qtdeclarative5-dev qml-module-qtquick-controls qml-module-qtquick-xmllistmodel qttools5-dev-tools qml-module-qtquick-dialogs qml-module-qt-labs-settings libqt5qml-graphicaleffects`

# 스캐너 옵션
`$ sudo apt install qtmultimedia5-dev qml-module-qtmultimedia libzbar-dev`

# 빌드
`$ cd wownero-gui`  
`$ ./build.sh`  

# 실행
The executable can be found in the build/release/bin folder.

# 문제발생

빌드는 성공했으나 실행시 에러가 난다. 이슈로 등록해둠

https://github.com/wownero/wownero/issues/4