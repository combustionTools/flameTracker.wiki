This section covers the editing functions available in the Flame Tracker, for example video trimming, cropping, and perspective correction.

The Flame Tracker can open images (single or a sequence) and videos with several formats (for more information, check the opencv-python package at https://pypi.org/project/opencv-python/).

1. In the first column of the GUI, first select the type of file to open: _image(s)_ or _video_, and then click on _open_.

For a video, the first column of the 'Preview box' will be populated with the information of the file opened (name, size, frame rate, total number of frames, duration), and the first frame is shown on the preview label of the GUI.
![Video opened](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video0.png)

For a single image, the slider for the preview is not active, and the GUI should look like this:
![Image opened](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video1.png)

For multiple images, select all the desired files. After the selection, the Flame Tracker will ask you for the frame rate that should be used for the images (to determine the duration of the sequence).
![Images opened](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video2.png)

To show the editing functions, we will consider the example video for simplicity (there are no differences with an image sequence). This video shows a flame spreading over a cotton sample against an air flow. Because of the experimental setup, the camera had to be tilted in order to show the entire sample through the available window, therefore the rectangular sample appears as a trapezoid. To correct the perspective, we need to specify the size of the sample (150 mm long and 50 mm wide) in the third column of the 'Preview box' under _Correction lengths (mm)_. To correct the image, we will have to click on the corners of the rectangular sample. After clicking on _Correct perspective_, a pop-up window will show the order of click to follow in the frame:
![clickorder](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video3.png)

Another window will show the frame to edit, and the clicked points are highlighted by red dots:
![perspective correction](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video4.png)

The perspective correction is applied to every frame, and the result is shown in the preview label.

It is also possible to change brightness and contrast of the video by using the relative sliders, which are expressed in percentage. By checking the _Grayscale_ box, the frames will be transformed from the RGB space to single channel gray image. If the corrections applied are not wanted anymore, a click on _Restore original_ will get rid of perspective correction, brightness and contrast.

The video can also be rotated by typing the desired angle in _Rotation (deg)_.

The scale, or pixel/mm ratio, is an essential parameter for quantitative measurements in the selected frames, and is indicated in the second column of the GUI. If the scale is not known a priori, it can be measured from a known length in the video by clicking on the _Measure scale_ button (the scale is assumed to be uniform in the entire frame). A new pop-up window will show the selected frame, and we can click on two points along a known distance. For example, we can use the horizontal length (it is usually better to determine the scale with a longer distance, so the horizontal length is preferred to the vertical length in this case) and click on the edges:
![measure scale](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video6.png)

After the clicks the Flame Tracker will ask you the distance between the two points in mm and will determine the scale (in this case it should be close to 10.6 px/mm).

The second column of the GUI also allows the trimming of the video by selecting first and last frame to consider. The preview label and the relative slider will adjust to the new frame range. For this example the first frame will be 1000 (avoiding initial frames where the igniter is powered) and the last one 4100. The parameter _Skip frames_ is optional and is not reflected in the preview label, but it will be consider when saving the edited video or for the analysis (more details below).

The rest of the second column of the GUI is dedicated to the selection of a Region Of Interest (ROI). The user can directly type in the values corresponding to the x,y location of the top left corner to consider, and width and height of the rectangular ROI. Alternatively, by clicking on _Select ROI_ the selected frame will show in a new window and you can simply click-and-drag the rectangle for the ROI. 
![select ROI](https://github.com/combustionTools/flameTracker/blob/main/imagesWiki/video7.png)

The ROI will be shown in the preview label as well, and you can check the accuracy of your selection by scrolling along the video.

All of the parameters considered until now can be saved in a csv file and later loaded by clicking on, respectively, _Save parameters_ and _Load parameters_ in the fourth column of the 'Preview box'.

To permanently apply the editing features, it is possible to save the video as a new file. By clicking on the _Export video_ button, the Flame Tracker will create a video with frame rate, codec and format specified by the user. Note that only the ROI will be exported, and in case a given number of frames is skipped, the frame rate will be different from the original one to keep the same total duration (fps_new = fps_orig/(skipped + 1)). The codec and format depend on your operating system, and might require some initial trial and error to find the right combination.

Remember that you can alway click on the _Help_ and the _?_ buttons to get information about the Flame Tracker GUI.


 
