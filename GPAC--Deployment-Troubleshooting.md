Put here anything you need to download to deploy anything.

https://github.com/gpac/node­gpac­dash

https://gpac.wp.mines­telecom.fr/dashcast/

http://hubblesource.stsci.edu/sources/video/clips/

sudo apt­get install libx264­dev

sudo apt­get install yasm

git clone git://source.ffmpeg.org/ffmpeg.git ffmpeg

cd ffmpeg

./configure ­­enable­shared ­­disable­debug ­­enable­libx264 ­­enable­avresample ­­enable-
gpl

make ­j

sudo make install

sudo apt­get install make pkg­config g++ zlib1g­dev firefox­dev libfreetype6­dev libjpeg62­dev 

libpng12­dev libopenjpeg­dev libmad0­dev libfaad­dev libogg­dev libvorbis­dev libtheora­dev 

liba52­0.7.4­dev libavcodec­dev libavformat­dev libavutil­dev libswscale­dev libavresample­dev

libxv­dev x11proto­video­dev libgl1­mesa­dev x11proto­gl­dev linux­sound­base libxvidcore­dev 

libssl­dev libjack­dev libasound2­dev libpulse­dev libsdl1.2­dev dvb­apps libavdevice­dev 

libmozjs185­dev libav­tools

sudo apt­get install gpac

Don’t “sudo apt­get install libavcodec­extra­53” Do “sudo apt­get install libavcodec­extra­54”

sudo apt­get install libavresample­dev

http://ubuntuforums.org/showthread.php?t=1215281

https://gpac.wp.mines­telecom.fr/2011/04/20/compiling­gpac­on­ubuntu/

https://github.com/gpac/gpac/issues/252

THIS

https://www.subhosting.net/client/knowledgebase.php?action=displayarticle&id=5

sudo apt­get install make pkg­config g++ zlib1g­dev libfreetype6­dev libjpeg62­dev libpng12­dev 

libopenjpeg­dev libmad0­dev libfaad­dev libogg­dev libvorbis­dev libtheora­dev liba52­0.7.4­dev 

libavcodec­dev libavformat­dev libavutil­dev libswscale­dev libxv­dev x11proto­video­dev libgl1­

mesa­dev x11proto­gl­dev linux­sound­base libxvidcore­dev libssl­dev libjack­dev libasound2­

dev libpulse­dev libsdl1.2­dev dvb­apps libavcodec­extra­53 libavdevice­dev libmozjs185­dev

MPEG DASH validator:

http://www­itec.uni­klu.ac.at/dash/?page_id=605

video_decoder.c: In function 'dc_video_decoder_read':

video_decoder.c:250:4: warning: implicit declaration of function 'avcodec_get_frame_defaults' [­

Wimplicit­function­declaration]

    avcodec_get_frame_defaults(video_data_node­>vframe);

  CC video_encoder.c

video_encoder.c: In function 'dc_video_encoder_open':

video_encoder.c:89:42: error: 'PIX_FMT_YUV420P' undeclared (first use in this function)

  video_output_file­>codec_ctx­>pix_fmt = PIX_FMT_YUV420P;


video_encoder.c:89:42: note: each undeclared identifier is reported only once for each function 

it appears in

video_encoder.c: In function 'dc_video_encoder_encode':

video_encoder.c:208:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>pts = video_codec_ctx­>coded_frame­>pkt_pts = pkt.pts;

video_encoder.c:208:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

video_encoder.c:209:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>pkt_dts = pkt.dts;

video_encoder.c:210:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>key_frame = (pkt.flags & AV_PKT_FLAG_KEY) ? 1 : 0;

make[2]: *** [video_encoder.o] Error 1




TEMPLATE:

Error:

ERR2:0 something went wrong

Solution:

edit .conf to say useCorrectSolution=true

Here is a fedora Tutorial ­> https://fedoraproject.org/wiki/Docker

We cannot connect to anything... ftp, docker, etc. but ping works?

I’m getting the error

gcc: error: unrecognized command line option ‘­Wl’

gcc: error: unrecognized command line option ‘­­warn­common’

make[1]: *** [libgpac.so] Error 1

make[1]: Leaving directory `/usr/local/src/gpac/src'

make: *** [lib] Error 2

when it runs ‘make lib’

no space left on device:

https://help.1and1.com/servers­c37684/dedicated­server­linux­c37687/administration-
c37694/increase­the­size­of­the­logical­volume­a756168.html

ffmpeg can’t find libraries:

https://forum.ivorde.com/ffmpeg­error­while­loading­shared­libraries­libavdevice­so­52­

cannot­open­shared­object­file­no­t129.html

libavcodec problems:

https://github.com/jiaaro/pydub/issues/95

  CC video_encoder.c

video_encoder.c: In function 'dc_video_encoder_open':

video_encoder.c:89:42: error: 'PIX_FMT_YUV420P' undeclared (first use in this function)

  video_output_file­>codec_ctx­>pix_fmt = PIX_FMT_YUV420P;

                                          ^

video_encoder.c:89:42: note: each undeclared identifier is reported only once for each 

function it appears in

video_encoder.c: In function 'dc_video_encoder_encode':

video_encoder.c:208:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>pts = video_codec_ctx­>coded_frame­>pkt_pts = 

pkt.pts;

     ^

video_encoder.c:208:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

video_encoder.c:209:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>pkt_dts = pkt.dts;

     ^

video_encoder.c:210:5: warning: 'coded_frame' is deprecated (declared at 

/usr/local/include/libavcodec/avcodec.h:2878) [­Wdeprecated­declarations]

     video_codec_ctx­>coded_frame­>key_frame = (pkt.flags & AV_PKT_FLAG_KEY) ? 1 : 

0;

     ^

make[2]: *** [video_encoder.o] Error 1

make[2]: Leaving directory `/home/gpac/applications/dashcast'

make[1]: *** [apps] Error 2

make[1]: Leaving directory `/home/gpac/applications'

make: *** [all] Error 2