## Latency

Have Machine 1 host a VLC stream.(https://www.videolan.org/doc/streaming-
howto/en/ch03.html)  Have our server encode and host the live stream. Machine 1 continuously 

makes requests for the video until it gets a response (Alternately, measure the latency based on 

the segment number being returned). Experiment with different bandwidths.

## Load Testing

Run bash scripts that encodes and hosts n live videos (The same video n times probably). Run 

latency tests on one of the videos to determine the effect of multiple streams. Determine an n

for which reliability is guaranteed (Need advice on how to do determine “reliable”). Determine if 

there is an effect on latency using the latency test above. Experiment with different bandwidths.