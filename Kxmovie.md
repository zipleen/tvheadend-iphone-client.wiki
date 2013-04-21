### Adding KXMOVIE

Kxmovie is a library which adds a ffmpeg player to the app. Adding ffmpeg has a lot of drawbacks:
- software only decoding of MPEG2 streams (your iOS device will drain)
- software only for MPEG4 - because tvheadend uses a mkv or TS container
- royalties for AC3
- royalties for MPEG2
- it's just slow, buggy (hangs a lot) and it's not polished enough
- if you can run hardware accelerated MPEG2 / MKV streams, then you can run XBMC which is the right app to do this.

But if you want to add kxmovie and test it:

Get the code:
    
    cd tvheadend-iphone-client/
    git clone --recursive git://github.com/kolyvan/kxmovie.git
    cd kxmovie
    rake

    # you need to have gas-preprocessor.pl in /usr/local/bin and have it 777, so 
    cp gas-preprocessor.pl /usr/local/bin
    sudo chmod 777 /usr/local/bin/gas-preprocessor.pl 

After the compilation is finished, drag the following files from kxmovie/kxmovie to the project
- KxMovieViewController.h
- kxmovie.bundle 

Go to Project / Target TvhClient / Build Phases , in the Link Binary With Libraries add all the .a files in kxmovie/output

Uncoment #define KXMOVIE in TVHPlayStreamHelpController.m

"Play Stream" should popup in a red button.