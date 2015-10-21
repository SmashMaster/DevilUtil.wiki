DevilUtil relies upon a few different libraries in order to function. You will have to include .jar files for these libraries in order to use the relevant functionality in DevilUtil.

The most important one is LWJGL, which is required to create a window and OpenGL context:

#### [LWJGL](http://www.lwjgl.org/) - [Download](http://build.lwjgl.org/stable/lwjgl.zip)

The other two are jFLAC and JOrbis, which provide support for loading FLAC and Ogg Vorbis audio files, respectively:

#### [jFLAC](http://jflac.sourceforge.net/) - [Download](http://sourceforge.net/projects/jflac/files/latest/download?source=files)
#### [JOrbis](http://www.jcraft.com/jorbis/) - [Download](http://www.jcraft.com/jorbis/jorbis-0.0.17.zip)

JOrbis is licensed under LGPL, so be careful if you intend to include it in a finished product. Make sure to provide its full sources and license, and do not use its code directly in your project unless your code is also licensed under GPL.