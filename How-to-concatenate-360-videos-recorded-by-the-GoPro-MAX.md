_originally from [a Reddit comment](https://www.reddit.com/r/GoProMAX/comments/fbiu7p/comment/fjey4sm/) by [u/gyepi](https://www.reddit.com/user/gyepi/), updated with improvements from [u/Madfcuk](https://www.reddit.com/user/Madfcuk/)'s [comment](https://www.reddit.com/r/GoProMAX/comments/fbiu7p/comment/fkrx87r/?utm_source=share&utm_medium=web2x&context=3); untested_

UPDATE: this process can be automated using a [Python script](https://github.com/victorlin/gopro-max-knowledge/blob/-/concat-gopro-max-exports.py) in the GitHub repository.

Unfortunately I found no way to concatenate the raw .360 files directly. What we can do is to export the .360 files to .mp4 files with the GoPro Player, concatenate these files with ffmpeg, and then reinject the sperical metadata using Google's Spatial Media Metadata Injector. The three software you will need for this are:

- https://gopro.com/help/articles/block/GoPro-Player
- https://www.ffmpeg.org/download.html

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
    ffmpeg -f concat -i input.txt -c copy -strict unofficial concatenated.mp4
    ```

    Ffmpeg will create the concatenated video file named concatenated.mp4 . `-strict unofficial` is necessary to avoid losing metadata that denotes spherical video.