### Clone rgbd_launch
```
roscd
cd ../src
git clone https://github.com/willie5588912/rgbd_launch.git
```

### Install freenect_stack dependency
```
rosdep install --from-paths freenect_stack
```

### Compile
```
cd ..
catkin_make -j8
```

### Run
Plug in your kinect, and run:
```
roslaunch freenect_launch freenect.launch
```