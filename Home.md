Changes:

```diff
diff --git i/src/LaserDetector.cpp w/src/LaserDetector.cpp
index d14d9ed..7a304bc 100755
--- i/src/LaserDetector.cpp
+++ w/src/LaserDetector.cpp
@@ -18,7 +18,7 @@ using namespace std;
 LaserDetector::LaserDetector(int num_hypotheses, double threshold, int list_size) : MAX_LASER_DIST_(5), MAX_LEGS_DIST_(0.65), threshold_(threshold), list_size_(list_size)
 {
 	//Open hypotheses file
-	f_hypotheses_ = fopen("/home/viki/tfg_ws/src/people_detector/src/legs_detector/training_data/hypo1.dat", "r");
+	f_hypotheses_ = fopen("/home/rayvburn/ros_workspace/ws_people_sim/src/people_detector/src/legs_detector/training_data/hypo1.dat", "r");
 	if (f_hypotheses_ == NULL)
 		ROS_ERROR("ERROR opening laser detector hypothesis file!");
 	ld_.load(f_hypotheses_, num_hypotheses);
diff --git i/src/PeopleDetector.cpp w/src/PeopleDetector.cpp
index 720f199..0e952c8 100755
--- i/src/PeopleDetector.cpp
+++ w/src/PeopleDetector.cpp
@@ -33,10 +33,10 @@ PeopleDetector::PeopleDetector() : MIN_INTERSECT_(0.3), MAX_STEP_(0.6)
 {
 
 	//Subscription and synchronization
-	imgSub_.subscribe(nh_, "/bumblenode/right/image_raw", 20);
-	cam_infoSub_.subscribe(nh_, "/bumblenode/right/camera_info", 20);
-	laserfrontSub_.subscribe(nh_, "/scanfront", 50);
-	laserbackSub_.subscribe(nh_, "/scanback", 50);
+	imgSub_.subscribe(nh_, "/xtion/rgb/image_raw", 20);
+	cam_infoSub_.subscribe(nh_, "/xtion/rgb/camera_info", 20);
+	laserfrontSub_.subscribe(nh_, "/scan_raw", 50);
+	laserbackSub_.subscribe(nh_, "/scan_dummy", 50);
```

---

Manually publish msg of the scanner on the back:

```bash
rostopic pub -r 10 -s /scan_dummy sensor_msgs/LaserScan "header: {seq: 0 stamp: now frame_id: 'base_laser_link'} angle_min: +1.91 angle_max: -1.91 angle_increment: 0.005774015 time_increment: 0.0 scan_time: 0.0 range_min: 0.0 range_max: 25.0 ranges: [999999.0] intensities: [0.0]"
```

a.k.a.

```bash
rostopic pub -r 10 -s /scan_dummy sensor_msgs/LaserScan "header:                                          seq: 0                                                                                                                                                                 stamp: now
  frame_id: 'base_laser_link'
angle_min: +1.91
angle_max: -1.91
angle_increment: 0.005774015
time_increment: 0.0
scan_time: 0.0
range_min: 0.0
range_max: 25.0
```