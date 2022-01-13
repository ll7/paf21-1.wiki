# How-To: Create new integration test .bag files

Build the file normally see [README](https://github.com/ll7/paf21-1/blob/master/README.md)

Instead of building the normal scenario go use the ros_check_scenario docker-compose.

```sh
cd scenarios/ros_check_scenario/
docker-compose up -d
```

Make sure to monitor this scenario and to shutdown the docker-container. This will write alot of data to your hard drive.
After finishing the recording make sure to close rviz before shutting down the containers or else the last bag file will stay active and not useable

Upload the files to your prefered hoster (We used the Uni Augsburg Megastore) and make sure to replace the following wget urls to the respective new ones.
```sh
cd components
mkdir recording
wget -O ./recording/recording_0.bag https://megastore.rz.uni-augsburg.de/get/2FkMSiLkR1/
wget -O ./recording/recording_1.bag https://megastore.rz.uni-augsburg.de/get/Vzfjj9atqL/
wget -O ./recording/recording_2.bag https://megastore.rz.uni-augsburg.de/get/jl73avCFAM/
wget -O ./recording/recording_3.bag https://megastore.rz.uni-augsburg.de/get/DWQcmFd7Jh/
wget -O ./recording/recording_4.bag https://megastore.rz.uni-augsburg.de/get/b02fO4jaLY/
wget -O ./recording/recording_5.bag https://megastore.rz.uni-augsburg.de/get/PvlkhB_lqn/
docker-compose -f integration-tests-compose.yml up --abort-on-container-exit
```