You need the vitasdk installed and the following dependencies :
* EasyRPG buildscripts for Vita : https://github.com/EasyRPG/buildscripts
* SDL 2 : https://github.com/Cpasjuste/SDL-Vita
* SDL_mixer 2 : https://github.com/usineur/SDL_mixer (perform: ```make -f Makefile.vita install```)
* SDL_image 2 : https://github.com/usineur/SDL_image (perform: ```make -f Makefile.vita install```)
* libkbdvita : https://github.com/usineur/libkbdvita
* *Optionally*, debugnet : https://github.com/psxdev/debugnet (for developers, add ```-DVITA_DEBUG``` into ```CFLAGS```)

Launch _make_ and that's all.
