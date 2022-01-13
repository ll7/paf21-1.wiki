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
wget -O ./recording/recording_0.bag <link to recording_0.bag>
wget -O ./recording/recording_1.bag <link to recording_1.bag>
wget -O ./recording/recording_2.bag <link to recording_2.bag>
wget -O ./recording/recording_3.bag <link to recording_3.bag>
wget -O ./recording/recording_4.bag <link to recording_4.bag>
wget -O ./recording/recording_5.bag <link to recording_5.bag>
docker-compose -f integration-tests-compose.yml up --abort-on-container-exit
```

make sure to to copy this changes into [/.github/workflows/ci-build.yml](https://github.com/ll7/paf21-1/blob/master/.github/workflows/ci-build.yml)