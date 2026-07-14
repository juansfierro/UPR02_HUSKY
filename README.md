# UPR02 HUSKY

## Cloning This Repo
It is recommend to clone this repo in your home directory to keep the file path short for convenience when typing certain commands.

## Visualizing Robot with RViz
### Visualizing the robot without a connection
The robot can be visualized on a desktop computer without needing to be present or connected using the "View Model" launch file provided by Clearpath.

Use the following command to launch RViz using the launch file.

```ros2 launch clearpath_viz view_model.launch.py setup_path:=SETUP_PATH```

> Replace ```SETUP_PATH``` with the path to the ```clearpath/``` folder in this repo, where the ```robot.yaml``` is located.

> Do not include ```~``` in the ```SETUP_PATH```, use ```$HOME``` instead.

> Make sure that ```SETUP_PATH``` ends with ```/```.

