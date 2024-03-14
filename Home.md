Welcome to the HistoGUI wiki!

This is a package to roughly plot data using a bare bones XLib interface. Originally designed for realtime data plotting across a ssh session, the package performs well with good responsiveness. I have expanded it to add 2D histograms along with the 1D, and if I have time I may add some simple fit functionality.

If the package is not working, check you have XLib installed. I can only speak for Mac, but [this](https://www.xquartz.org) is what I use. If it is still not working, make sure you are compiling with the flag `-lX11` or it won't work. Remember, this is written in C++ and uses vectors to handle the data.

I hope you enjoy using it! If you do find a good use for it, please do get in touch to let me know what you have done!

Dan