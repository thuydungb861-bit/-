# 实习雷达学习


## 速腾16线激光雷达

RS-LiDAR-16 默认通过网口输出 UDP 数据。

- 雷达供电后开始转动
- 雷达网口接到电脑或车载工控机有线网卡
- 官方默认网络通常是：
  - 雷达 IP：`192.168.1.200`
  - 电脑 IP：`192.168.1.102`
  - 子网掩码：`255.255.255.0`
  - MSOP 端口：`6699`  雷达推送点云数据的端口。
  - DIFOP 端口：`7788` 雷达推送设备信息（如转速、序列号）的端口。
## YAML文件分析

```common:   
  msg_source: 1  #从网口在线接收雷达实时报文
  send_packet_ros: true  #表示是否把原始数据包发布到 ROS 话题中。
  send_point_cloud_ros: true  #表示是否发布点云数据到 ROS 话题。

  lidar:
  - driver:   lidar  #是一个列表当前配置了 1 台雷达
      lidar_type: RS16  #雷达类型
      msop_port: 6699
      difop_port: 7788
      imu_port: 0    #IMU 数据端口。
      host_address: 0.0.0.0  #表示监听本机所有网卡地址。
      group_address: 0.0.0.0  #不使用组播
      use_vlan: false     #表示网络包是否带 VLAN 标签
      user_layer_bytes: 0  #表示在协议数据前面额外有多少用户自定义字节。
      tail_layer_bytes: 0  #表示数据尾部额外有多少字节。
      min_distance: 0.2
      max_distance: 150.0
      use_lidar_clock: false  #表示是否使用雷达自身时钟作为时间戳
      dense_points: false     #表示是否输出“稠密点云”。
      ts_first_point: true   #表示一帧点云时间戳取第一个点的时间。
      wait_for_difop: true   #表示启动时是否等待 DIFOP 包
      start_angle: 0    
      end_angle: 360
      split_frame_mode: 1    #通常表示分帧模式，常见可能有：按固定角度切分按固定包数/块数切分按完整一圈切分
      split_angle: 0        #如果按角度分帧，表示从哪个角度切分，比如每转到 0° 生成一帧。
      num_blks_split: 1    #如果按角度分帧，表示从哪个角度切分，比如每转到 0° 生成一帧
      pcap_repeat: true   #如果是离线播放，播完是否循环。
      pcap_rate: 1.0   
      pcap_path: ""

      # Mounting pose of the LiDAR in the vehicle body frame.
      x: 0.0
      y: 0.0
      z: 0.0
      roll: 0.0
      pitch: 0.0
      yaw: 0.0

    ros:
      ros_frame_id: rslidar  #表示发布到 ROS 的消息使用的坐标系名字是
      ros_recv_packet_topic: /rslidar_packets
      ros_send_packet_topic: /rslidar_packets
      ros_send_imu_data_topic: /rslidar_imu_data
      ros_send_point_cloud_topic: /rslidar_points
      ros_queue_length: 100
