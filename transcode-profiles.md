
| name           | format     | default bitrate (kilobits/s) | description                                                                                                 |
|----------------|------------|-----------------------------:|-------------------------------------------------------------------------------------------------------------|
| `mp3`          | mp3        | **128 kb/s**                 | transcode to mp3 at 128 kb/s                                                                                |
| `mp3_320`      | mp3        | **320 kb/s**                 | transcode to mp3 at 320 kb/s                                                                                |
| `mp3_rg`       | mp3        | **128 kb/s**                 | transcode to mp3 at 128 kb/s, force replay gain, strip replay gain tags                                     |
| `opus`         | opus       | **96 kb/s**                  | transcode to opus at 96 kb/s [(see recommended bitrates)](https://wiki.xiph.org/Opus_Recommended_Settings)  |
| `opus_rg`      | opus       | **96 kb/s**                  | transcode to opus at 96 kb/s, force replay gain, strip replay gain metadata                                 |
| `opus_car`     | opus       | **96 kb/s**                  | same as above, but with a higher target baseline gain. good for listening in loud enironments like a car    |
| `opus_128`     | opus       | **128 kb/s**                 | transcode to opus at 128 kb/s [(see recommended bitrates)](https://wiki.xiph.org/Opus_Recommended_Settings) |
| `opus_128_rg`  | opus       | **128 kb/s**                 | transcode to opus at 128 kb/s, force replay gain, strip replay gain metadata                                |
| `opus_128_car` | opus       | **128 kb/s**                 | same as above, but with a higher target baseline gain. good for listening in loud enironments like a car    |
| `opus_192`     | opus       | **192 kb/s**                 | transcode to opus at 192 kb/s [(see recommended bitrates)](https://wiki.xiph.org/Opus_Recommended_Settings) |

-----

most of these profiles subprocess [ffmpeg](https://ffmpeg.org/). to see the flags used, see [transcode.go](https://github.com/sentriz/gonic/blob/master/transcode/transcode.go) :eyes: 

![image](https://user-images.githubusercontent.com/6832539/200440827-7f56ee1a-191d-4f3e-9506-20a3cd211dc2.png)
