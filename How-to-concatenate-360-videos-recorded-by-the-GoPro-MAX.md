_originally from [a Reddit comment](https://www.reddit.com/r/GoProMAX/comments/fbiu7p/comment/fjey4sm/) by [u/gyepi](https://www.reddit.com/user/gyepi/); untested_

Unfortunately I found no way to concatenate the raw .360 files directly. What we can do is to export the .360 files to .mp4 files with the GoPro Player, concatenate these files with ffmpeg, and then reinject the sperical metadata using Google's Spatial Media Metadata Injector. The three software you will need for this are:

- https://gopro.com/help/articles/block/GoPro-Player
- https://www.ffmpeg.org/download.html
- https://github.com/google/spatial-media/releases

After installing all of these, here are the steps (for Mac, for Windows it should be analogous):

1. Open the .360 files with the GoPro Player and under File/Export as... export them as 5.6k or 4k videos (exporting in 4k is going to be much faster without much data loss; use the default HEVC encoding). The end result is going to be a series of .mp4 spherical 360 video files, say, named as input1.mp4, input2.mp4, ..., inputN.mp4

2. In the same directory where you have input1.mp4, input2.mp4, ..., inputN.mp4, create a file named input.txt , whose content is the list of the .mp4 files that you want to concatenate, in order, prefaced with the word "file", in our example:

    ```
    file input1.mp4
    file input2.mp4
    file ...
    file inputN.mp4
    ```

3. Open the Terminal, change the directory to where you have the .mp4 files and the input.txt, and use the following command:

    ```
    ffmpeg -f concat -i input.txt -c copy concatenated.mp4
    ```

    Ffmpeg will create the concatenated video file named concatenated.mp4 . We are not done yet, however, because for some reason ffmpeg does not assign the correct metadata for the file, and the end-result is going to be an equirectangular, but flattened-out .mp4 file. I couldn't figure out how to use ffmpeg to change back to the correct metadata, but fortunately there is a work-around.

4. Using the Spatial Media Metadata Injector open concatenated.mp4 , check the box "My video is spherical (3D)", and press "Inject metadata". You can now save the metadata-injected file, with the default name concatenated_injected.mp4 . Congratulations, you have successfully concatenated your 360 spherical video files.