Pull the code off of github:

git clone https://github.com/gpac/gpac.git gpac

sudo apt­get install build­essential

sudo apt­get install make pkg­config g++ zlib1g­dev firefox­dev libfreetype6­dev 

libjpeg62­dev libpng12­dev libopenjpeg­dev libmad0­dev libfaad­dev libogg­dev 

libvorbis­dev libtheora­dev liba52­0.7.4­dev libavcodec­dev libavformat­dev libavutil­dev 

libswscale­dev libavresample­dev libxv­dev x11proto­video­dev libgl1­mesa­dev 

x11proto­gl­dev linux­sound­base libxvidcore­dev libssl­dev libjack­dev libasound2­dev 

libpulse­dev libsdl1.2­dev dvb­apps libavcodec­extra­54 libavdevice­dev libmozjs185­dev

sudo apt­get update

./configure

make

sudo make install

sudo make install­lib