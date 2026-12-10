## Vidéo
<?xml version='1.0' encoding='utf-8'?>
<mlt LC_NUMERIC="en_US.UTF-8" producer="main_bin" root="D:/krita" version="7.43.0">
 <profile colorspace="709" description="1980x1080 24.00fps" display_aspect_den="6" display_aspect_num="11" frame_rate_den="1" frame_rate_num="24" height="1080" progressive="1" sample_aspect_den="1" sample_aspect_num="1" width="1980"/>
 <producer id="producer0" in="00:00:00.000" out="00:06:43.875">
  <property name="length">2147483647</property>
  <property name="eof">continue</property>
  <property name="resource">black</property>
  <property name="aspect_ratio">1</property>
  <property name="mlt_service">color</property>
  <property name="kdenlive:playlistid">black_track</property>
  <property name="mlt_image_format">rgba</property>
  <property name="set.test_audio">0</property>
 </producer>
 <playlist id="playlist0">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <playlist id="playlist1">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor0" in="00:00:00.000">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist0"/>
  <track hide="video" producer="playlist1"/>
  <filter id="filter0">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter1">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter2">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <playlist id="playlist2">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <playlist id="playlist3">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor1" in="00:00:00.000">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist2"/>
  <track hide="video" producer="playlist3"/>
  <filter id="filter3">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter4">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter5">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain0" out="00:00:01.958">
  <property name="length">48</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/xhixhi.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">12</property>
  <property name="kdenlive:control_uuid">{695b7923-18d6-46d4-b134-db3a85c21f92}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">34304</property>
  <property name="kdenlive:file_hash">5004d1bf624f7321ca9ac47d58425497</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Album:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Artist:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Bitrate:">129 kb/s</property>
  <property name="kdenlive:meta.extractor.Composer:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Copyright:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Genre:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Release Year:">2023</property>
  <property name="kdenlive:meta.extractor.Title:">www.voicy.network</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc59.4.</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2mp41</property>
  <property name="meta.attr.encoder.markup">Lavf59.4.101</property>
  <property name="meta.attr.title.markup">www.voicy.network</property>
  <property name="meta.attr.album.markup">www.voicy.network</property>
  <property name="meta.attr.album_artist.markup">www.voicy.network</property>
  <property name="meta.attr.artist.markup">www.voicy.network</property>
  <property name="meta.attr.copyright.markup">www.voicy.network</property>
  <property name="meta.attr.date.markup">2023</property>
  <property name="meta.attr.composer.markup">www.voicy.network</property>
  <property name="meta.attr.genre.markup">www.voicy.network</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <chain id="chain1" out="00:00:01.250">
  <property name="length">31</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/vroom-vroom-path.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">14</property>
  <property name="kdenlive:control_uuid">{ce3c56a8-2334-4459-a977-dc75863df456}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">54765</property>
  <property name="kdenlive:file_hash">06e9c96cae69033639f6929c9bff2a85</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">326 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">48000</property>
  <property name="meta.media.0.codec.channels">1</property>
  <property name="meta.media.0.codec.layout">mono</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">320000</property>
  <property name="meta.attr.encoder.markup">Lavf59.27.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <producer id="producer1" in="00:00:00.000" out="00:00:01.750">
  <property name="length">43</property>
  <property name="eof">pause</property>
  <property name="resource">0.6:C:/Users/2654302/Downloads/backflip.mp3</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">48000</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">216533</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc59.37</property>
  <property name="meta.attr.encoder.markup">Lavf58.76.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="warp_speed">0.6</property>
  <property name="warp_resource">C:/Users/2654302/Downloads/backflip.mp3</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{a27e40f1-f5e3-4c7a-85f8-aaa0126d3209}</property>
  <property name="astream">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
  <property name="kdenlive:id">15</property>
  <property name="warp_pitch">0</property>
 </producer>
 <playlist id="playlist4">
  <property name="kdenlive:audio_track">1</property>
  <blank length="00:00:07.417"/>
  <entry in="00:00:00.000" out="00:00:01.958" producer="chain0">
   <property name="kdenlive:id">12</property>
  </entry>
  <blank length="00:00:01.250"/>
  <entry in="00:00:00.000" out="00:00:01.250" producer="chain1">
   <property name="kdenlive:id">14</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter6" out="00:00:00.292">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
   </filter>
  </entry>
  <entry in="00:00:00.000" out="00:00:01.250" producer="chain1">
   <property name="kdenlive:id">14</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter7" out="00:00:00.333">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
  </entry>
  <blank length="00:00:02.042"/>
  <entry in="00:00:00.000" out="00:00:01.750" producer="producer1">
   <property name="kdenlive:id">15</property>
  </entry>
 </playlist>
 <playlist id="playlist5">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor2" in="00:00:00.000" out="00:00:17.042">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist4"/>
  <track hide="video" producer="playlist5"/>
  <filter id="filter8">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter9">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter10">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain2" out="00:00:05.708">
  <property name="length">138</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/countdown-3-2-1-go.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">10</property>
  <property name="kdenlive:control_uuid">{6de9d96b-1d7c-4e74-9d6e-4ac3c7509853}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">139944</property>
  <property name="kdenlive:file_hash">df05092445f4dc35ff3d4330ea1f0578</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">193 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <chain id="chain3" out="00:00:01.333">
  <property name="length">33</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/wait-whatttt.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">13</property>
  <property name="kdenlive:control_uuid">{8343fd1d-dba6-4d93-a5fd-c458ef56b74c}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">23706</property>
  <property name="kdenlive:file_hash">6ec234cef06265557af3969abfbeeb22</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Artist:">Jontron</property>
  <property name="kdenlive:meta.extractor.Bitrate:">129 kb/s</property>
  <property name="kdenlive:meta.extractor.Title:">WAIT, WHAT</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc57.10</property>
  <property name="meta.attr.major_brand.markup">M4A </property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">M4A mp42isom</property>
  <property name="meta.attr.artist.markup">Jontron</property>
  <property name="meta.attr.title.markup">WAIT, WHAT</property>
  <property name="meta.attr.compilation.markup">0</property>
  <property name="meta.attr.gapless_playback.markup">0</property>
  <property name="meta.attr.iTunNORM.markup"> 00003166 0000318A 00012CFD 00013352 000003E6 000003E6 00008A5D 0000898D 000003CF 000003E6</property>
  <property name="meta.attr.iTunSMPB.markup"> 00000000 00000840 00000000 000000000000EFC0 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000</property>
  <property name="meta.attr.Encoding Params.markup">vers</property>
  <property name="meta.attr.encoder.markup">Lavf57.83.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <chain id="chain4" out="00:00:11.042">
  <property name="length">266</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/car-sound-by-mouth.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">11</property>
  <property name="kdenlive:control_uuid">{3c96f475-39cc-40ca-aa9b-16f04fbb2a04}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">267839</property>
  <property name="kdenlive:file_hash">8d1e68e6a4fdc72d8e2f41450f246d7a</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">192 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <playlist id="playlist6">
  <property name="kdenlive:audio_track">1</property>
  <blank length="00:00:06.833"/>
  <entry in="00:00:03.792" out="00:00:04.333" producer="chain2">
   <property name="kdenlive:id">10</property>
   <filter id="filter11" in="00:00:03.792" out="00:00:03.875">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
  </entry>
  <blank length="00:00:01.875"/>
  <entry in="00:00:00.000" out="00:00:01.333" producer="chain3">
   <property name="kdenlive:id">13</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter12" in="00:00:01.000" out="00:00:01.333">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
   </filter>
  </entry>
  <blank length="00:00:02.417"/>
  <entry in="00:00:00.000" out="00:00:01.750" producer="chain4">
   <property name="kdenlive:id">11</property>
   <filter id="filter13" out="00:00:00.417">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
   <filter id="filter14" in="00:00:01.375" out="00:00:01.750">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
   </filter>
  </entry>
  <blank length="00:00:02.417"/>
  <entry in="00:00:03.208" out="00:00:03.542" producer="chain4">
   <property name="kdenlive:id">11</property>
  </entry>
  <blank length="00:00:00.625"/>
  <entry in="00:00:03.583" out="00:00:06.958" producer="chain4">
   <property name="kdenlive:id">11</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter15" in="00:00:03.583" out="00:00:04.042">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
  </entry>
  <blank length="00:00:00.542"/>
  <entry in="00:00:07.000" out="00:00:11.042" producer="chain4">
   <property name="kdenlive:id">11</property>
  </entry>
 </playlist>
 <playlist id="playlist7">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor3" in="00:00:00.000" out="00:00:26.292">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist6"/>
  <track hide="video" producer="playlist7"/>
  <filter id="filter16">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter17">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter18">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain5" out="00:00:05.708">
  <property name="length">138</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/countdown-3-2-1-go.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">10</property>
  <property name="kdenlive:control_uuid">{6de9d96b-1d7c-4e74-9d6e-4ac3c7509853}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">139944</property>
  <property name="kdenlive:file_hash">df05092445f4dc35ff3d4330ea1f0578</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">193 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <playlist id="playlist8">
  <property name="kdenlive:audio_track">1</property>
  <blank length="00:00:05.292"/>
  <entry in="00:00:02.375" out="00:00:03.375" producer="chain5">
   <property name="kdenlive:id">10</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter19" in="00:00:03.167" out="00:00:03.375">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
   </filter>
   <filter id="filter20" in="00:00:02.375" out="00:00:02.583">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
   </filter>
  </entry>
 </playlist>
 <playlist id="playlist9">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor4" in="00:00:00.000" out="00:00:06.292">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist8"/>
  <track hide="video" producer="playlist9"/>
  <filter id="filter21">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter22">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter23">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain6" out="00:00:05.708">
  <property name="length">138</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/countdown-3-2-1-go.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">10</property>
  <property name="kdenlive:control_uuid">{6de9d96b-1d7c-4e74-9d6e-4ac3c7509853}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">139944</property>
  <property name="kdenlive:file_hash">df05092445f4dc35ff3d4330ea1f0578</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">193 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <playlist id="playlist10">
  <property name="kdenlive:audio_track">1</property>
  <blank length="00:00:03.083"/>
  <entry in="00:00:00.000" out="00:00:02.333" producer="chain6">
   <property name="kdenlive:id">10</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter24" out="00:00:00.917">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
   <filter id="filter25" in="00:00:01.958" out="00:00:02.333">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
   </filter>
  </entry>
 </playlist>
 <playlist id="playlist11">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor5" in="00:00:00.000" out="00:00:05.417">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist10"/>
  <track hide="video" producer="playlist11"/>
  <filter id="filter26">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter27">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter28">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain7" out="00:00:13.917">
  <property name="length">335</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/car-drive-sound-effect_grHdSdD (1).mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">7</property>
  <property name="kdenlive:control_uuid">{3d65c08e-6678-42cf-b734-5872da439580}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">112358</property>
  <property name="kdenlive:file_hash">ddd3a9b7ad2be6a17e9e32f425cc3699</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">64 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">1</property>
  <property name="meta.media.0.codec.layout">mono</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">64000</property>
  <property name="meta.attr.0.stream.encoder.markup">LAME3.100</property>
  <property name="meta.attr.major_brand.markup">mp42</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">isommp42</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <playlist id="playlist12">
  <property name="kdenlive:audio_track">1</property>
  <blank length="00:00:02.042"/>
  <entry in="00:00:00.000" out="00:00:01.792" producer="chain7">
   <property name="kdenlive:id">7</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter29" in="00:00:00.792" out="00:00:01.792">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
   </filter>
   <filter id="filter30" out="00:00:00.375">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadein</property>
    <property name="gain">0</property>
    <property name="end">1</property>
   </filter>
  </entry>
 </playlist>
 <playlist id="playlist13">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor6" in="00:00:00.000" out="00:00:03.833">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist12"/>
  <track hide="video" producer="playlist13"/>
  <filter id="filter31">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter32">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter33">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain8" out="00:00:06.875">
  <property name="length">166</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/brrrrrrrr-voiture.mp3</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">6</property>
  <property name="kdenlive:control_uuid">{2177ac47-74df-45ca-b563-d7f7fe870657}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">158692</property>
  <property name="kdenlive:file_hash">d6786eae94596a42f940635b6ba556b2</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">182 kb/s</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">181981</property>
  <property name="meta.attr.0.stream.encoder.markup">LAME3.100</property>
  <property name="meta.attr.TXXX.markup">isommp42</property>
  <property name="xml">was here</property>
  <property name="mute_on_pause">0</property>
  <property name="set.test_audio">0</property>
  <property name="set.test_image">1</property>
 </chain>
 <playlist id="playlist14">
  <property name="kdenlive:audio_track">1</property>
  <entry in="00:00:00.000" out="00:00:02.000" producer="chain8">
   <property name="kdenlive:id">6</property>
   <property name="kdenlive:activeeffect">0</property>
   <filter id="filter34" in="00:00:00.542" out="00:00:02.000">
    <property name="window">75</property>
    <property name="max_gain">20dB</property>
    <property name="channel_mask">-1</property>
    <property name="mlt_service">volume</property>
    <property name="kdenlive_id">fadeout</property>
    <property name="gain">1</property>
    <property name="end">0</property>
    <property name="kdenlive:collapsed">0</property>
   </filter>
  </entry>
 </playlist>
 <playlist id="playlist15">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor7" in="00:00:00.000" out="00:00:02.000">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist14"/>
  <track hide="video" producer="playlist15"/>
  <filter id="filter35">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter36">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter37">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <playlist id="playlist16"/>
 <playlist id="playlist17"/>
 <tractor id="tractor8" in="00:00:00.000">
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <property name="kdenlive:locked_track">1</property>
  <track hide="audio" producer="playlist16"/>
  <track hide="audio" producer="playlist17"/>
 </tractor>
 <producer id="producer2" in="00:00:00.000" out="00:00:28.833">
  <property name="length">693</property>
  <property name="eof">pause</property>
  <property name="resource">0.3:Vrai version Final du projet KRITA....mp4</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="warp_speed">0.3</property>
  <property name="warp_resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="vstream">0</property>
  <property name="astream">-1</property>
  <property name="set.test_audio">1</property>
  <property name="set.test_image">0</property>
  <property name="kdenlive:id">5</property>
  <property name="warp_pitch">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
 </producer>
 <producer id="producer3" in="00:00:00.000" out="00:00:28.833">
  <property name="length">693</property>
  <property name="eof">pause</property>
  <property name="resource">0.3:Vrai version Final du projet KRITA....mp4</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="warp_speed">0.3</property>
  <property name="warp_resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="vstream">0</property>
  <property name="astream">-1</property>
  <property name="set.test_audio">1</property>
  <property name="set.test_image">0</property>
  <property name="kdenlive:id">5</property>
  <property name="warp_pitch">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
 </producer>
 <producer id="producer4" in="00:00:00.000" out="00:00:28.833">
  <property name="length">693</property>
  <property name="eof">pause</property>
  <property name="resource">0.3:Vrai version Final du projet KRITA....mp4</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="warp_speed">0.3</property>
  <property name="warp_resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="vstream">0</property>
  <property name="astream">-1</property>
  <property name="set.test_audio">1</property>
  <property name="set.test_image">0</property>
  <property name="kdenlive:id">5</property>
  <property name="warp_pitch">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
 </producer>
 <producer id="producer5" in="00:00:00.000" out="00:00:28.833">
  <property name="length">693</property>
  <property name="eof">pause</property>
  <property name="resource">0.3:Vrai version Final du projet KRITA....mp4</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="warp_speed">0.3</property>
  <property name="warp_resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="vstream">0</property>
  <property name="astream">-1</property>
  <property name="set.test_audio">1</property>
  <property name="set.test_image">0</property>
  <property name="kdenlive:id">5</property>
  <property name="warp_pitch">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
 </producer>
 <producer id="producer6" in="00:00:00.000" out="00:00:28.833">
  <property name="length">693</property>
  <property name="eof">pause</property>
  <property name="resource">0.3:Vrai version Final du projet KRITA....mp4</property>
  <property name="aspect_ratio">1</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="warp_speed">0.3</property>
  <property name="warp_resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">timewarp</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="vstream">0</property>
  <property name="astream">-1</property>
  <property name="set.test_audio">1</property>
  <property name="set.test_image">0</property>
  <property name="kdenlive:id">5</property>
  <property name="warp_pitch">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
 </producer>
 <playlist id="playlist18">
  <entry in="00:00:00.000" out="00:00:03.750" producer="producer2">
   <property name="kdenlive:id">5</property>
  </entry>
  <entry in="00:00:03.792" out="00:00:04.458" producer="producer3">
   <property name="kdenlive:id">5</property>
  </entry>
  <entry in="00:00:04.500" out="00:00:07.000" producer="producer4">
   <property name="kdenlive:id">5</property>
  </entry>
  <entry in="00:00:07.042" out="00:00:07.083" producer="producer5">
   <property name="kdenlive:id">5</property>
  </entry>
  <entry in="00:00:07.125" out="00:00:28.833" producer="producer6">
   <property name="kdenlive:id">5</property>
  </entry>
 </playlist>
 <playlist id="playlist19"/>
 <tractor id="tractor9" in="00:00:00.000" out="00:00:28.833">
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="audio" producer="playlist18"/>
  <track hide="audio" producer="playlist19"/>
 </tractor>
 <tractor id="{cad88741-c291-4a4f-bb25-430ba9de6cf9}" in="00:00:00.000" out="00:00:28.833">
  <property name="kdenlive:uuid">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:clipname">Séquence 1</property>
  <property name="kdenlive:sequenceproperties.hasAudio">1</property>
  <property name="kdenlive:sequenceproperties.hasVideo">1</property>
  <property name="kdenlive:sequenceproperties.activeTrack">2</property>
  <property name="kdenlive:sequenceproperties.tracksCount">10</property>
  <property name="kdenlive:sequenceproperties.documentuuid">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:control_uuid">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:duration">00:00:28.875</property>
  <property name="kdenlive:maxduration">693</property>
  <property name="kdenlive:producer_type">17</property>
  <property name="kdenlive:id">3</property>
  <property name="kdenlive:clip_type">0</property>
  <property name="kdenlive:file_size">0</property>
  <property name="kdenlive:folderid">2</property>
  <property name="kdenlive:sequenceproperties.audioTarget">7</property>
  <property name="kdenlive:sequenceproperties.disablepreview">0</property>
  <property name="kdenlive:sequenceproperties.position">675</property>
  <property name="kdenlive:sequenceproperties.scrollPos">0</property>
  <property name="kdenlive:sequenceproperties.tracks">10</property>
  <property name="kdenlive:sequenceproperties.verticalzoom">1</property>
  <property name="kdenlive:sequenceproperties.videoTarget">8</property>
  <property name="kdenlive:sequenceproperties.zonein">0</property>
  <property name="kdenlive:sequenceproperties.zoneout">75</property>
  <property name="kdenlive:sequenceproperties.zoom">1</property>
  <property name="kdenlive:sequenceproperties.groups">[
]
</property>
  <property name="kdenlive:sequenceproperties.guides">[
]
</property>
  <track producer="producer0"/>
  <track producer="tractor0"/>
  <track producer="tractor1"/>
  <track producer="tractor2"/>
  <track producer="tractor3"/>
  <track producer="tractor4"/>
  <track producer="tractor5"/>
  <track producer="tractor6"/>
  <track producer="tractor7"/>
  <track producer="tractor8"/>
  <track producer="tractor9"/>
  <transition id="transition0">
   <property name="a_track">0</property>
   <property name="b_track">1</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition1">
   <property name="a_track">0</property>
   <property name="b_track">2</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition2">
   <property name="a_track">0</property>
   <property name="b_track">3</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition3">
   <property name="a_track">0</property>
   <property name="b_track">4</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition4">
   <property name="a_track">0</property>
   <property name="b_track">5</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition5">
   <property name="a_track">0</property>
   <property name="b_track">6</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition6">
   <property name="a_track">0</property>
   <property name="b_track">7</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition7">
   <property name="a_track">0</property>
   <property name="b_track">8</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition8">
   <property name="a_track">0</property>
   <property name="b_track">9</property>
   <property name="compositing">0</property>
   <property name="distort">0</property>
   <property name="rotate_center">0</property>
   <property name="mlt_service">qtblend</property>
   <property name="kdenlive_id">qtblend</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
  </transition>
  <transition id="transition9">
   <property name="a_track">0</property>
   <property name="b_track">10</property>
   <property name="compositing">0</property>
   <property name="distort">0</property>
   <property name="rotate_center">0</property>
   <property name="mlt_service">qtblend</property>
   <property name="kdenlive_id">qtblend</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
  </transition>
  <filter id="filter38">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter39">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain9" out="00:00:08.625">
  <property name="length">208</property>
  <property name="eof">pause</property>
  <property name="resource">Vrai version Final du projet KRITA....mp4</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">video</property>
  <property name="meta.media.0.stream.frame_rate">24</property>
  <property name="meta.media.0.stream.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.width">1980</property>
  <property name="meta.media.0.codec.height">1080</property>
  <property name="meta.media.0.codec.rotate">0</property>
  <property name="meta.media.0.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.0.codec.sample_aspect_ratio">1</property>
  <property name="meta.media.0.codec.colorspace">709</property>
  <property name="meta.media.0.codec.name">h264</property>
  <property name="meta.media.0.codec.long_name">H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10</property>
  <property name="meta.media.0.codec.bit_rate">2405936</property>
  <property name="meta.attr.0.stream.handler_name.markup">VideoHandler</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc62.11.100 libopenh264</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2avc1mp41</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">-1</property>
  <property name="video_index">0</property>
  <property name="vstream">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">2</property>
  <property name="meta.media.has_b_frames">0</property>
  <property name="meta.media.width">1980</property>
  <property name="meta.media.height">1080</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
  <property name="kdenlive:control_uuid">{9d6de17e-bc48-42bc-b169-8b43bbe8c681}</property>
  <property name="kdenlive:id">5</property>
  <property name="kdenlive:clip_type">2</property>
  <property name="kdenlive:file_size">2608147</property>
  <property name="kdenlive:file_hash">7c6d105aaf756aef9618d9c19e2832b9</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:zone_in">0</property>
  <property name="kdenlive:zone_out">208</property>
  <property name="kdenlive:monitorPosition">121</property>
 </chain>
 <chain id="chain10" out="00:00:06.875">
  <property name="length">166</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/brrrrrrrr-voiture.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">181981</property>
  <property name="meta.attr.0.stream.encoder.markup">LAME3.100</property>
  <property name="meta.attr.TXXX.markup">isommp42</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">6</property>
  <property name="kdenlive:control_uuid">{2177ac47-74df-45ca-b563-d7f7fe870657}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">158692</property>
  <property name="kdenlive:file_hash">d6786eae94596a42f940635b6ba556b2</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">182 kb/s</property>
  <property name="kdenlive:monitorPosition">149</property>
 </chain>
 <chain id="chain11" out="00:00:13.917">
  <property name="length">335</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/car-drive-sound-effect_grHdSdD (1).mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">1</property>
  <property name="meta.media.0.codec.layout">mono</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">64000</property>
  <property name="meta.attr.0.stream.encoder.markup">LAME3.100</property>
  <property name="meta.attr.major_brand.markup">mp42</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">isommp42</property>
  <property name="meta.attr.encoder.markup">Lavf62.3.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">7</property>
  <property name="kdenlive:control_uuid">{3d65c08e-6678-42cf-b734-5872da439580}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">112358</property>
  <property name="kdenlive:file_hash">ddd3a9b7ad2be6a17e9e32f425cc3699</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">64 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain12" out="00:00:01.042">
  <property name="length">26</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/green-light-crab-game.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc57.10</property>
  <property name="meta.attr.encoder.markup">Lavf57.83.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">8</property>
  <property name="kdenlive:control_uuid">{f4095bfe-0b62-469f-afa8-a394ae3bf71a}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">17807</property>
  <property name="kdenlive:file_hash">47db11029c0e89e1d728b09ce4aaddef</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">130 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain13" out="00:00:00.542">
  <property name="length">14</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/2015-06-28-0112-40-1.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc57.10</property>
  <property name="meta.attr.encoder.markup">Lavf57.83.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">9</property>
  <property name="kdenlive:control_uuid">{93a0fb18-2a8d-4fca-b3b8-659bc4d59e3d}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">10284</property>
  <property name="kdenlive:file_hash">87ae86b0d5a1a4e3ab68c38a2656169d</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">131 kb/s</property>
  <property name="kdenlive:monitorPosition">13</property>
 </chain>
 <chain id="chain14" out="00:00:05.708">
  <property name="length">138</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/countdown-3-2-1-go.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">10</property>
  <property name="kdenlive:control_uuid">{6de9d96b-1d7c-4e74-9d6e-4ac3c7509853}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">139944</property>
  <property name="kdenlive:file_hash">df05092445f4dc35ff3d4330ea1f0578</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">193 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain15" out="00:00:11.042">
  <property name="length">266</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/car-sound-by-mouth.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">192000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc58.54</property>
  <property name="meta.attr.major_brand.markup">dash</property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">iso6mp41</property>
  <property name="meta.attr.encoder.markup">Lavf58.29.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">11</property>
  <property name="kdenlive:control_uuid">{3c96f475-39cc-40ca-aa9b-16f04fbb2a04}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">267839</property>
  <property name="kdenlive:file_hash">8d1e68e6a4fdc72d8e2f41450f246d7a</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">192 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain16" out="00:00:01.958">
  <property name="length">48</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/xhixhi.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc59.4.</property>
  <property name="meta.attr.major_brand.markup">isom</property>
  <property name="meta.attr.minor_version.markup">512</property>
  <property name="meta.attr.compatible_brands.markup">isomiso2mp41</property>
  <property name="meta.attr.encoder.markup">Lavf59.4.101</property>
  <property name="meta.attr.title.markup">www.voicy.network</property>
  <property name="meta.attr.album.markup">www.voicy.network</property>
  <property name="meta.attr.album_artist.markup">www.voicy.network</property>
  <property name="meta.attr.artist.markup">www.voicy.network</property>
  <property name="meta.attr.copyright.markup">www.voicy.network</property>
  <property name="meta.attr.date.markup">2023</property>
  <property name="meta.attr.composer.markup">www.voicy.network</property>
  <property name="meta.attr.genre.markup">www.voicy.network</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">12</property>
  <property name="kdenlive:control_uuid">{695b7923-18d6-46d4-b134-db3a85c21f92}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">34304</property>
  <property name="kdenlive:file_hash">5004d1bf624f7321ca9ac47d58425497</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Album:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Artist:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Bitrate:">129 kb/s</property>
  <property name="kdenlive:meta.extractor.Composer:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Copyright:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Genre:">www.voicy.network</property>
  <property name="kdenlive:meta.extractor.Release Year:">2023</property>
  <property name="kdenlive:meta.extractor.Title:">www.voicy.network</property>
  <property name="kdenlive:monitorPosition">47</property>
 </chain>
 <chain id="chain17" out="00:00:01.333">
  <property name="length">33</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/wait-whatttt.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">44100</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">128000</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc57.10</property>
  <property name="meta.attr.major_brand.markup">M4A </property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">M4A mp42isom</property>
  <property name="meta.attr.artist.markup">Jontron</property>
  <property name="meta.attr.title.markup">WAIT, WHAT</property>
  <property name="meta.attr.compilation.markup">0</property>
  <property name="meta.attr.gapless_playback.markup">0</property>
  <property name="meta.attr.iTunNORM.markup"> 00003166 0000318A 00012CFD 00013352 000003E6 000003E6 00008A5D 0000898D 000003CF 000003E6</property>
  <property name="meta.attr.iTunSMPB.markup"> 00000000 00000840 00000000 000000000000EFC0 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000</property>
  <property name="meta.attr.Encoding Params.markup">vers</property>
  <property name="meta.attr.encoder.markup">Lavf57.83.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">13</property>
  <property name="kdenlive:control_uuid">{8343fd1d-dba6-4d93-a5fd-c458ef56b74c}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">23706</property>
  <property name="kdenlive:file_hash">6ec234cef06265557af3969abfbeeb22</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Artist:">Jontron</property>
  <property name="kdenlive:meta.extractor.Bitrate:">129 kb/s</property>
  <property name="kdenlive:meta.extractor.Title:">WAIT, WHAT</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain18" out="00:00:01.250">
  <property name="length">31</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/vroom-vroom-path.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">48000</property>
  <property name="meta.media.0.codec.channels">1</property>
  <property name="meta.media.0.codec.layout">mono</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">320000</property>
  <property name="meta.attr.encoder.markup">Lavf59.27.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">14</property>
  <property name="kdenlive:control_uuid">{ce3c56a8-2334-4459-a977-dc75863df456}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">54765</property>
  <property name="kdenlive:file_hash">06e9c96cae69033639f6929c9bff2a85</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">326 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <chain id="chain19" out="00:00:01.042">
  <property name="length">26</property>
  <property name="eof">pause</property>
  <property name="resource">C:/Users/2654302/Downloads/backflip.mp3</property>
  <property name="mlt_service">avformat</property>
  <property name="meta.media.nb_streams">1</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">48000</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">mp3float</property>
  <property name="meta.media.0.codec.long_name">MP3 (MPEG audio layer 3)</property>
  <property name="meta.media.0.codec.bit_rate">216533</property>
  <property name="meta.attr.0.stream.encoder.markup">Lavc59.37</property>
  <property name="meta.attr.encoder.markup">Lavf58.76.100</property>
  <property name="seekable">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">-1</property>
  <property name="astream">0</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">15</property>
  <property name="kdenlive:control_uuid">{a27e40f1-f5e3-4c7a-85f8-aaa0126d3209}</property>
  <property name="kdenlive:clip_type">1</property>
  <property name="kdenlive:file_size">29277</property>
  <property name="kdenlive:file_hash">4bd6a19e0becc696d85ed320bed3855f</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
  <property name="kdenlive:meta.extractor.Bitrate:">217 kb/s</property>
  <property name="kdenlive:monitorPosition">0</property>
 </chain>
 <playlist id="main_bin">
  <property name="kdenlive:folder.-1.2">Séquences</property>
  <property name="kdenlive:sequenceFolder">2</property>
  <property name="kdenlive:docproperties.audioChannels">2</property>
  <property name="kdenlive:docproperties.binsort">100</property>
  <property name="kdenlive:docproperties.browserurl">C:/Users/2654302/Downloads/</property>
  <property name="kdenlive:docproperties.documentid">1796840676499</property>
  <property name="kdenlive:docproperties.enableTimelineZone">0</property>
  <property name="kdenlive:docproperties.enableexternalproxy">0</property>
  <property name="kdenlive:docproperties.enableproxy">0</property>
  <property name="kdenlive:docproperties.externalproxyparams"/>
  <property name="kdenlive:docproperties.generateimageproxy">0</property>
  <property name="kdenlive:docproperties.generateproxy">0</property>
  <property name="kdenlive:docproperties.guidesCategories">[
    {
        "color": "#9b59b6",
        "comment": "Catégorie 1",
        "index": 0
    },
    {
        "color": "#3daee9",
        "comment": "Catégorie 2",
        "index": 1
    },
    {
        "color": "#1abc9c",
        "comment": "Catégorie 3",
        "index": 2
    },
    {
        "color": "#1cdc9a",
        "comment": "Catégorie 4",
        "index": 3
    },
    {
        "color": "#c9ce3b",
        "comment": "Catégorie 5",
        "index": 4
    },
    {
        "color": "#fdbc4b",
        "comment": "Catégorie 6",
        "index": 5
    },
    {
        "color": "#f39c1f",
        "comment": "Catégorie 7",
        "index": 6
    },
    {
        "color": "#f47750",
        "comment": "Catégorie 8",
        "index": 7
    },
    {
        "color": "#da4453",
        "comment": "Catégorie 9",
        "index": 8
    }
]
</property>
  <property name="kdenlive:docproperties.kdenliveversion">26.08.3</property>
  <property name="kdenlive:docproperties.patchversion">1</property>
  <property name="kdenlive:docproperties.previewextension"/>
  <property name="kdenlive:docproperties.previewparameters"/>
  <property name="kdenlive:docproperties.profile">C:/Users/2654302/AppData/Roaming/kdenlive/profiles/customprofile1</property>
  <property name="kdenlive:docproperties.proxyextension"/>
  <property name="kdenlive:docproperties.proxyimageminsize">2000</property>
  <property name="kdenlive:docproperties.proxyimagesize">800</property>
  <property name="kdenlive:docproperties.proxyminsize">1000</property>
  <property name="kdenlive:docproperties.proxyparams"/>
  <property name="kdenlive:docproperties.proxyresize">640</property>
  <property name="kdenlive:docproperties.seekOffset">30000</property>
  <property name="kdenlive:docproperties.sessionid">{49e12427-90b2-488d-8b94-a2bb558cf2f9}</property>
  <property name="kdenlive:docproperties.uuid">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:docproperties.version">1.1</property>
  <property name="kdenlive:expandedFolders"/>
  <property name="kdenlive:binZoom">4</property>
  <property name="kdenlive:extraBins">project_bin:-1:0</property>
  <property name="kdenlive:documentnotes"/>
  <property name="kdenlive:documentnotesversion">2</property>
  <property name="kdenlive:docproperties.opensequences">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:docproperties.activetimeline">{cad88741-c291-4a4f-bb25-430ba9de6cf9}</property>
  <property name="kdenlive:docproperties.layout">{
    "allDockWidgets": [
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 11,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "timeline"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "project_bin"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 3,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 3,
                "wasFloating": false
            },
            "uniqueName": "library"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "subtitles"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "textedit"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "timeremap"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "markers"
        },
        {
            "lastCloseReason": 1,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 0,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "screengrab"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 1,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "audiospectrum"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 3,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "clipmonitor"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "projectmonitor"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "clip_properties"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 4,
                "wasFloating": false
            },
            "uniqueName": "notes_widget"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 9,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "media_browser"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 10,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "onlineresources"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "effect_stack"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "effect_list"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "transition_list"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 138,
                    "width": 100,
                    "x": 2,
                    "y": 43
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "undo_history"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "mixer"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 6,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "vectorscope"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 5,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "waveform"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 7,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "rgb_parade"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 8,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "histogram"
        }
    ],
    "closedDockWidgets": [
        "library",
        "subtitles",
        "textedit",
        "timeremap",
        "markers",
        "screengrab",
        "audiospectrum",
        "clip_properties",
        "notes_widget",
        "media_browser",
        "onlineresources",
        "effect_list",
        "transition_list",
        "undo_history",
        "mixer",
        "vectorscope",
        "waveform",
        "rgb_parade",
        "histogram"
    ],
    "floatingWindows": [],
    "mainWindows": [
        {
            "affinities": null,
            "geometry": {
                "height": 2054,
                "width": 3840,
                "x": 0,
                "y": 34
            },
            "isVisible": true,
            "multiSplitterLayout": {
                "frames": {
                    "4625": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "timeline"
                        ],
                        "geometry": {
                            "height": 1033,
                            "width": 3052,
                            "x": 0,
                            "y": 888
                        },
                        "id": "4625",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "timeline",
                        "options": 0
                    },
                    "4656": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "clipmonitor",
                            "library"
                        ],
                        "geometry": {
                            "height": 888,
                            "width": 1308,
                            "x": 1176,
                            "y": 0
                        },
                        "id": "4656",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "clipmonitor",
                        "options": 0
                    },
                    "4718": {
                        "currentTabIndex": 1,
                        "dockWidgets": [
                            "mixer",
                            "effect_stack",
                            "timeremap",
                            "subtitles"
                        ],
                        "geometry": {
                            "height": 1033,
                            "width": 784,
                            "x": 3052,
                            "y": 888
                        },
                        "id": "4718",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "effect_stack",
                        "options": 0
                    },
                    "4854": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "project_bin",
                            "transition_list",
                            "effect_list",
                            "clip_properties",
                            "undo_history"
                        ],
                        "geometry": {
                            "height": 888,
                            "width": 1176,
                            "x": 0,
                            "y": 0
                        },
                        "id": "4854",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "project_bin",
                        "options": 0
                    },
                    "5033": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "projectmonitor",
                            "textedit",
                            "notes_widget"
                        ],
                        "geometry": {
                            "height": 888,
                            "width": 1352,
                            "x": 2484,
                            "y": 0
                        },
                        "id": "5033",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "projectmonitor",
                        "options": 0
                    }
                },
                "layout": {
                    "children": [
                        {
                            "children": [
                                {
                                    "children": [
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 95,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524279
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 103,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524265,
                                                    "width": 524270
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "guestId": "4854",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 888,
                                                    "width": 1176,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 295,
                                                    "width": 298
                                                },
                                                "percentageWithinParent": 0.30656934306569344
                                            }
                                        },
                                        {
                                            "guestId": "4656",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 888,
                                                    "width": 1308,
                                                    "x": 1176,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 238,
                                                    "width": 326
                                                },
                                                "percentageWithinParent": 0.3409801876955162
                                            }
                                        },
                                        {
                                            "guestId": "5033",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 888,
                                                    "width": 1352,
                                                    "x": 2484,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 487,
                                                    "width": 674
                                                },
                                                "percentageWithinParent": 0.3524504692387904
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 82,
                                                    "x": 1832,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 167,
                                                    "x": 1747,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524251
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 92,
                                                    "x": 1822,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 81,
                                                    "x": 1833,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 508,
                                                    "width": 478,
                                                    "x": 1074,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 523905,
                                                    "width": 523960
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 508,
                                                    "width": 378,
                                                    "x": 1536,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524174,
                                                    "width": 524011
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        }
                                    ],
                                    "isContainer": true,
                                    "isVisible": false,
                                    "orientation": 1,
                                    "sizingInfo": {
                                        "geometry": {
                                            "height": 888,
                                            "width": 3836,
                                            "x": 0,
                                            "y": 0
                                        },
                                        "maxSizeHint": {
                                            "height": 524325,
                                            "width": 1572879
                                        },
                                        "minSize": {
                                            "height": 487,
                                            "width": 1298
                                        },
                                        "percentageWithinParent": 0.4622592399791775
                                    }
                                },
                                {
                                    "children": [
                                        {
                                            "guestId": "4625",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 1033,
                                                    "width": 3052,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524338,
                                                    "width": 524300
                                                },
                                                "minSize": {
                                                    "height": 144,
                                                    "width": 95
                                                },
                                                "percentageWithinParent": 0.7956204379562044
                                            }
                                        },
                                        {
                                            "guestId": "4718",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 1033,
                                                    "width": 784,
                                                    "x": 3052,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524360
                                                },
                                                "minSize": {
                                                    "height": 169,
                                                    "width": 157
                                                },
                                                "percentageWithinParent": 0.20437956204379562
                                            }
                                        }
                                    ],
                                    "isContainer": true,
                                    "isVisible": false,
                                    "orientation": 1,
                                    "sizingInfo": {
                                        "geometry": {
                                            "height": 1033,
                                            "width": 3836,
                                            "x": 0,
                                            "y": 888
                                        },
                                        "maxSizeHint": {
                                            "height": 524305,
                                            "width": 1048660
                                        },
                                        "minSize": {
                                            "height": 157,
                                            "width": 252
                                        },
                                        "percentageWithinParent": 0.5377407600208225
                                    }
                                }
                            ],
                            "isContainer": true,
                            "isVisible": false,
                            "orientation": 2,
                            "sizingInfo": {
                                "geometry": {
                                    "height": 1921,
                                    "width": 3836,
                                    "x": 0,
                                    "y": 0
                                },
                                "maxSizeHint": {
                                    "height": 1048630,
                                    "width": 1048660
                                },
                                "minSize": {
                                    "height": 644,
                                    "width": 1298
                                },
                                "percentageWithinParent": 1.0
                            }
                        }
                    ],
                    "isContainer": true,
                    "isVisible": false,
                    "orientation": 1,
                    "sizingInfo": {
                        "geometry": {
                            "height": 1921,
                            "width": 3836,
                            "x": 0,
                            "y": 0
                        },
                        "maxSizeHint": {
                            "height": 16777215,
                            "width": 16777215
                        },
                        "minSize": {
                            "height": 90,
                            "width": 80
                        },
                        "percentageWithinParent": 0.0
                    }
                }
            },
            "normalGeometry": {
                "height": 0,
                "width": 0,
                "x": 0,
                "y": 0
            },
            "options": 0,
            "screenIndex": 0,
            "screenSize": {
                "height": 2160,
                "width": 3840
            },
            "uniqueName": "KdenliveKDDock",
            "windowState": 0
        }
    ],
    "screenInfo": [
        {
            "devicePixelRatio": 1.0,
            "geometry": {
                "height": 2160,
                "width": 3840,
                "x": 0,
                "y": 0
            },
            "index": 0,
            "name": "CB322QK"
        }
    ],
    "serializationVersion": 3
}</property>
  <property name="kdenlive:folder.-1.16">Folder</property>
  <property name="xml_retain">1</property>
  <entry in="00:00:00.000" out="00:00:00.000" producer="{cad88741-c291-4a4f-bb25-430ba9de6cf9}"/>
  <entry in="00:00:00.000" out="00:00:08.625" producer="chain9"/>
  <entry in="00:00:00.000" out="00:00:06.875" producer="chain10"/>
  <entry in="00:00:00.000" out="00:00:13.917" producer="chain11"/>
  <entry in="00:00:00.000" out="00:00:01.042" producer="chain12"/>
  <entry in="00:00:00.000" out="00:00:00.542" producer="chain13"/>
  <entry in="00:00:00.000" out="00:00:05.708" producer="chain14"/>
  <entry in="00:00:00.000" out="00:00:11.042" producer="chain15"/>
  <entry in="00:00:00.000" out="00:00:01.958" producer="chain16"/>
  <entry in="00:00:00.000" out="00:00:01.333" producer="chain17"/>
  <entry in="00:00:00.000" out="00:00:01.250" producer="chain18"/>
  <entry in="00:00:00.000" out="00:00:01.042" producer="chain19"/>
 </playlist>
 <tractor id="tractor10" in="00:00:00.000" out="00:00:28.833">
  <property name="kdenlive:projectTractor">1</property>
  <track in="00:00:00.000" out="00:00:28.833" producer="{cad88741-c291-4a4f-bb25-430ba9de6cf9}"/>
 </tractor>
</mlt>


