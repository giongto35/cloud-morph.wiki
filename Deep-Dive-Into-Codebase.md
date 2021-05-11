Code Pointers:
- These processes run together with WebService when spawn: https://github.com/giongto35/cloud-morph/blob/master/winvm/supervisord.conf

   _[program:Xvfb] command=/usr/bin/Xvfb :99 _ Create Virtual Video Buffer at port :99  
   _[program:pulseaudio] command=pulseaudio --exit-idle-time=-1_: Create Virtual Audio (pulse). Don't need to bind to any port, app still can output audio to it.  
   _[program:syncinput] command=wine syncinput.exe_ : Script to listen from Web Message to simulate Windows OS Event  
   _[program:wineapp] command=wine %(ENV_appfile)s %(ENV_wineoptions)s environment=DISPLAY=:99_  : Run Wine app and attach virtual DISPLAY :99 to it  
   _[program:ffmpeg] command=ffmpeg -r 30 -f x11grab -f rtp rtp://%(ENV_dockerhost)s:5004_ : Video encoding read from Virtual display and export Video RTP stream at port 5004  
   _[program:ffmpegaudio] command=ffmpeg -f pulse -rtp rtp://%(ENV_dockerhost)s:4004_ : Audio encoding read from Virtual Audio and export Audio RTP stream at port 4004  

- CloudAppClient is core CloudApp component interacting with those process https://github.com/giongto35/cloud-morph/blob/master/pkg/core/go/cloudapp/cloudapp.go#L68  
    - Listen from Video stream at 5004 and push to Video Stream Channel: https://github.com/giongto35/cloud-morph/blob/master/pkg/core/go/cloudapp/cloudapp.go#L90
    - Listen from Audio stream at 4004 and push to Audio Stream Channel: https://github.com/giongto35/cloud-morph/blob/master/pkg/core/go/cloudapp/cloudapp.go#L94