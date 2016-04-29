Before using the belote computer vision, the Python environment needs to be initialized. This has been tested with Ubuntu 15.10 .

Install prerequisites:

`sudo apt-get install pkg-config libgtk2.0-dev qt-sdk qt5-default`
`sudo apt-get install libavdevice-dev libzbar-dev`

Create the environment:

`source ~/.local/bin/virtualenvwrapper.sh`
`#mkvirtualenv OCR`
`workon OCR`

`pip install numpy matplotlib PySide zbar`


`cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/home/rutger/Downloads/opencv3/opencv-3.1.0 -D OPENCV_EXTRA_MODULES_PATH=/home/rutger/Downloads/opencv3/opencv_contrib/modules -D USE_ffmpeg=ON -D BUILD_opencv_python3=ON -D PYTHON2_EXECUTABLE=/home/rutger/.virtualenvs/OCR/bin/python -D PYTHON_INCLUDE_DIR=/home/rutger/.virtualenvs/OCR/include/python2.7 -D PYTHON_LIBRARY=/usr/lib/x86_64-linux-gnu/libpython2.7.so -D PYTHON2_NUMPY_INCLUDE_DIRS=/home/rutger/.virtualenvs/OCR/local/lib/python2.7/site-packages/numpy /home/rutger/Downloads/opencv3/opencv-3.1.0`

`make -j7`
`make install`

`cd ~/.virtualenvs/OCR/lib/python2.7/site-packages/`
`ln -s /home/rutger/Downloads/opencv3/opencv-3.1.0/lib/python2.7/dist-packages/cv2.so`



Fore debugging purposes, please change the render template of matplotlib:

`nano /home/rutger/.virtualenvs/OCR/local/lib/python2.7/site-packages/matplotlib/mpl-data/matplotlibrc`

And change template to: `template: GTKAgg`
