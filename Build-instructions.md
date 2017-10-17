You need the vitasdk installed and the following dependencies :
* EasyRPG buildscripts for Vita : https://github.com/EasyRPG/buildscripts
* SDL 2 : https://github.com/Cpasjuste/SDL-Vita
* SDL_mixer 2 : http://hg.libsdl.org/SDL_mixer (perform: make -f [Makefile.vita.SDL2_mixer](https://www.ferb.fr/vita/makefiles/Makefile.vita.SDL2_mixer) install)
* SDL_image 2 : http://hg.libsdl.org/SDL_image (perform: make -f [Makefile.vita.SDL2_image](https://www.ferb.fr/vita/makefiles/Makefile.vita.SDL2_image) install)
* libkbdvita : https://github.com/usineur/libkbdvita
* *Optionally*, debugnet : https://github.com/psxdev/debugnet (for developers, add ```-DVITA_DEBUG``` into ```CFLAGS```)

Then do _mkdir build && cd build && cmake .. && make_ and that's all.
