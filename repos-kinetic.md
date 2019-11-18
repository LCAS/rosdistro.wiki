{'acado': {'external_dependencies': set(['catkin']),
           'internal_dependencies': set([]),
           'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__acado__ubuntu_xenial_amd64/',
           'packages': {'acado': {'authors': '',
                                  'deps': set(['catkin']),
                                  'description': 'ACADO Toolkit',
                                  'license': 'LGPLv3',
                                  'maintainers': ['Marc Hanheide'],
                                  'name': 'acado',
                                  'repository': 'acado',
                                  'status': 'released'}},
           'required_by_repositories': set(['oru_navigation']),
           'requires_repositories': set([]),
           'status': 'released',
           'type': 'git',
           'url': 'https://github.com/LCAS/acado.git',
           'version': 'stable'},
 'bayes_tracking': {'external_dependencies': set(['catkin',
                                                  'cv_bridge',
                                                  'roscpp']),
                    'internal_dependencies': set([]),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__bayes_tracking__ubuntu_xenial_amd64/',
                    'packages': {'bayes_tracking': {'authors': ['Nicola Bellotto'],
                                                    'deps': set(['catkin',
                                                                 'cv_bridge',
                                                                 'roscpp']),
                                                    'description': 'The bayestracking package uses extended or unscented Kalman filters to track movement. The constant velocity model has been designed to track the movement of people in cartesian space in particular.',
                                                    'license': 'MIT',
                                                    'maintainers': ['Christian Dondrup',
                                                                    'Marc Hanheide'],
                                                    'name': 'bayes_tracking',
                                                    'repository': 'bayes_tracking',
                                                    'status': 'released'}},
                    'required_by_repositories': set(['strands_perception_people']),
                    'requires_repositories': set([]),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/LCAS/bayestracking.git',
                    'version': 'master'},
 'catkin_simple': {'external_dependencies': set(['catkin']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__catkin_simple__ubuntu_xenial_amd64/',
                   'packages': {'catkin_simple': {'authors': ['William Woodall',
                                                              'Dirk Thomas'],
                                                  'deps': set(['catkin']),
                                                  'description': 'catkin, simpler',
                                                  'license': 'BSD',
                                                  'maintainers': ['Marc Hanheide'],
                                                  'name': 'catkin_simple',
                                                  'repository': 'catkin_simple',
                                                  'status': 'released'}},
                   'required_by_repositories': set(['pcl_catkin_c11']),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/catkin_simple.git',
                   'version': 'master'},
 'coordination_oru_ros': {'external_dependencies': set(['catkin',
                                                        'message_generation',
                                                        'message_runtime',
                                                        'rosjava_build_tools',
                                                        'rosjava_messages',
                                                        'roslib']),
                          'internal_dependencies': set(['coordination_oru_msgs',
                                                        'genjava',
                                                        'orunav_msgs']),
                          'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__coordination_oru_ros__ubuntu_xenial_amd64/',
                          'packages': {'coordination_oru_msgs': {'authors': '',
                                                                 'deps': set(['catkin',
                                                                              'genjava',
                                                                              'orunav_msgs',
                                                                              'rosjava_build_tools',
                                                                              'roslib']),
                                                                 'description': 'The coordination_oru_msgs package',
                                                                 'license': 'TODO',
                                                                 'maintainers': ['Marc Hanheide'],
                                                                 'name': 'coordination_oru_msgs',
                                                                 'repository': 'coordination_oru_ros',
                                                                 'status': 'released'},
                                       'coordination_oru_ros': {'authors': '',
                                                                'deps': set(['catkin',
                                                                             'coordination_oru_msgs',
                                                                             'genjava',
                                                                             'message_generation',
                                                                             'message_runtime',
                                                                             'rosjava_build_tools',
                                                                             'rosjava_messages',
                                                                             'roslib']),
                                                                'description': 'The coordination_oru_ros package',
                                                                'license': 'GPLv3',
                                                                'maintainers': ['Federico Pecora'],
                                                                'name': 'coordination_oru_ros',
                                                                'repository': 'coordination_oru_ros',
                                                                'status': 'released'}},
                          'required_by_repositories': set([]),
                          'requires_repositories': set(['genjava',
                                                        'oru_navigation']),
                          'status': 'released',
                          'type': 'git',
                          'url': 'https://github.com/FedericoPecora/coordination_oru_ros.git',
                          'version': 'master'},
 'depth_sensors': {'external_dependencies': set(['catkin',
                                                 'controller_manager',
                                                 'turtlebot_description']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__depth_sensors__ubuntu_xenial_amd64/',
                   'packages': {'asus_description': {'authors': ['Manuel Fernandez'],
                                                     'deps': set(['catkin',
                                                                  'kinect_control',
                                                                  'turtlebot_description']),
                                                     'description': 'Description of Asus xtion pro live sensor.',
                                                     'license': 'BSD',
                                                     'maintainers': ['Manuel Fernandez'],
                                                     'name': 'asus_description',
                                                     'repository': 'depth_sensors',
                                                     'status': 'released'},
                                'depth_sensors': {'authors': ['Marvin Ludersdorfer'],
                                                  'deps': set(['catkin',
                                                               'kinect2_description',
                                                               'kinect_control',
                                                               'kinect_description',
                                                               'senz3d_description',
                                                               'simple_description']),
                                                  'description': 'URDF and meshes describing the Kinect V2 and Senz3d depth sensors.',
                                                  'license': 'BSD',
                                                  'maintainers': ['Manuel Fernandez'],
                                                  'name': 'depth_sensors',
                                                  'repository': 'depth_sensors',
                                                  'status': 'released'},
                                'kinect2_description': {'authors': ['Marvin Ludersdorfer'],
                                                        'deps': set(['catkin']),
                                                        'description': 'Description of Kinect V2 sensor on a stand. This package contains the URDF and meshes describing the Kinect V2.',
                                                        'license': 'BSD',
                                                        'maintainers': ['Manuel Fernandez'],
                                                        'name': 'kinect2_description',
                                                        'repository': 'depth_sensors',
                                                        'status': 'released'},
                                'kinect_control': {'authors': ['Marvin Ludersdorfer'],
                                                   'deps': set(['catkin',
                                                                'controller_manager']),
                                                   'description': 'Publishes the state information for the Kinect stand.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Manuel Fernandez'],
                                                   'name': 'kinect_control',
                                                   'repository': 'depth_sensors',
                                                   'status': 'released'},
                                'kinect_description': {'authors': ['Marvin Ludersdorfer'],
                                                       'deps': set(['catkin']),
                                                       'description': 'Description of Kinect V2 sensor on a stand. This package contains the URDF and meshes describing the Kinect V2 sensor and a stand to place it on.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Marvin Ludersdorfer'],
                                                       'name': 'kinect_description',
                                                       'repository': 'depth_sensors',
                                                       'status': 'released'},
                                'senz3d_description': {'authors': ['Marvin Ludersdorfer'],
                                                       'deps': set(['catkin']),
                                                       'description': 'Description of Senz3d sensor. This package contains the URDF and meshes describing the Senz3d web camera.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Manuel Fernandez'],
                                                       'name': 'senz3d_description',
                                                       'repository': 'depth_sensors',
                                                       'status': 'released'},
                                'simple_description': {'authors': ['Marvin Ludersdorfer'],
                                                       'deps': set(['catkin']),
                                                       'description': 'Description of a very simple color camera for debugging purposes. This package contains the URDF describing a simple RGB camera.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Manuel Fernandez'],
                                                       'name': 'simple_description',
                                                       'repository': 'depth_sensors',
                                                       'status': 'released'}},
                   'required_by_repositories': set(['ncnr_uol',
                                                    'oru_navigation',
                                                    'thorvald',
                                                    'uol_cmp9767m']),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/depth_sensors.git',
                   'version': 'master'},
 'executive_smach_strands': {'external_dependencies': set(['actionlib',
                                                           'actionlib_msgs',
                                                           'catkin',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'rospy',
                                                           'rostest',
                                                           'rostopic',
                                                           'std_msgs',
                                                           'std_srvs']),
                             'internal_dependencies': set([]),
                             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__executive_smach_strands__ubuntu_xenial_amd64/',
                             'packages': {'executive_smach': {'authors': ['Jonathan Bohren',
                                                                          'Wim Meeussen'],
                                                              'deps': set(['catkin',
                                                                           'smach',
                                                                           'smach_msgs',
                                                                           'smach_ros']),
                                                              'description': 'This metapackage depends on the SMACH library and ROS SMACH integration packages.',
                                                              'license': 'BSD',
                                                              'maintainers': ['Marc Hanheide'],
                                                              'name': 'executive_smach',
                                                              'repository': 'executive_smach_strands',
                                                              'status': 'released'},
                                          'smach': {'authors': ['Jonathan Bohren'],
                                                    'deps': set(['catkin']),
                                                    'description': 'SMACH is a task-level architecture for rapidly creating complex robot behavior. At its core, SMACH is a ROS-independent Python library to build hierarchical state machines. SMACH is a new library that takes advantage of very old concepts in order to quickly create robust robot behavior with maintainable and modular code.',
                                                    'license': 'BSD',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'smach',
                                                    'repository': 'executive_smach_strands',
                                                    'status': 'released'},
                                          'smach_msgs': {'authors': ['Jonathan Bohren'],
                                                         'deps': set(['catkin',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'std_msgs']),
                                                         'description': 'this package contains a set of messages that are used by the introspection interfaces for smach.',
                                                         'license': 'BSD',
                                                         'maintainers': ['Marc Hanheide'],
                                                         'name': 'smach_msgs',
                                                         'repository': 'executive_smach_strands',
                                                         'status': 'released'},
                                          'smach_ros': {'authors': ['Jonathan Bohren'],
                                                        'deps': set(['actionlib',
                                                                     'actionlib_msgs',
                                                                     'catkin',
                                                                     'rospy',
                                                                     'rostest',
                                                                     'rostopic',
                                                                     'smach',
                                                                     'smach_msgs',
                                                                     'std_msgs',
                                                                     'std_srvs']),
                                                        'description': 'The smach_ros package contains extensions for the SMACH library to integrate it tightly with ROS. For example, SMACH-ROS can call ROS services, listen to ROS topics, and integrate with',
                                                        'license': 'BSD',
                                                        'maintainers': ['Marc Hanheide'],
                                                        'name': 'smach_ros',
                                                        'repository': 'executive_smach_strands',
                                                        'status': 'released'}},
                             'required_by_repositories': set(['strands_hri',
                                                              'strands_navigation',
                                                              'strands_recovery_behaviours']),
                             'requires_repositories': set([]),
                             'status': 'released',
                             'type': 'git',
                             'url': 'https://github.com/strands-project/executive_smach.git',
                             'version': 'indigo-devel'},
 'franka_ros_lcas': {'external_dependencies': set(['actionlib',
                                                   'actionlib_msgs',
                                                   'catkin',
                                                   'control_msgs',
                                                   'controller_interface',
                                                   'controller_manager',
                                                   'dynamic_reconfigure',
                                                   'geometry_msgs',
                                                   'hardware_interface',
                                                   'joint_limits_interface',
                                                   'joint_state_publisher',
                                                   'message_generation',
                                                   'message_runtime',
                                                   'panda_moveit_config',
                                                   'pluginlib',
                                                   'realtime_tools',
                                                   'robot_state_publisher',
                                                   'roscpp',
                                                   'rospy',
                                                   'rostest',
                                                   'sensor_msgs',
                                                   'std_msgs',
                                                   'tf',
                                                   'tf2_msgs',
                                                   'urdf',
                                                   'xacro',
                                                   'xmlrpcpp']),
                     'internal_dependencies': set(['franka_control',
                                                   'franka_description',
                                                   'franka_gripper',
                                                   'franka_hw',
                                                   'franka_msgs',
                                                   'libfranka']),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__franka_ros_lcas__ubuntu_xenial_amd64/',
                     'packages': {'franka_control': {'authors': ['Franka Emika GmbH'],
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
                                                                  'catkin',
                                                                  'controller_interface',
                                                                  'controller_manager',
                                                                  'franka_description',
                                                                  'franka_gripper',
                                                                  'franka_hw',
                                                                  'franka_msgs',
                                                                  'geometry_msgs',
                                                                  'joint_state_publisher',
                                                                  'libfranka',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'pluginlib',
                                                                  'realtime_tools',
                                                                  'robot_state_publisher',
                                                                  'roscpp',
                                                                  'sensor_msgs',
                                                                  'tf',
                                                                  'tf2_msgs']),
                                                     'description': 'franka_control provides a hardware node to control a Franka Emika research robot',
                                                     'license': 'Apache 2.0',
                                                     'maintainers': ['Riccardo Polvara',
                                                                     'Mohamed Sorour',
                                                                     'Marc Hanheide'],
                                                     'name': 'franka_control',
                                                     'repository': 'franka_ros_lcas',
                                                     'status': 'released'},
                                  'franka_description': {'authors': ['Franka Emika GmbH'],
                                                         'deps': set(['catkin',
                                                                      'xacro']),
                                                         'description': 'franka_description contains URDF files and meshes of Franka Emika robots',
                                                         'license': 'Apache 2.0',
                                                         'maintainers': ['Riccardo Polvara',
                                                                         'Mohamed Sorour',
                                                                         'Marc Hanheide'],
                                                         'name': 'franka_description',
                                                         'repository': 'franka_ros_lcas',
                                                         'status': 'released'},
                                  'franka_example_controllers': {'authors': ['Franka Emika GmbH'],
                                                                 'deps': set(['catkin',
                                                                              'controller_interface',
                                                                              'dynamic_reconfigure',
                                                                              'franka_control',
                                                                              'franka_description',
                                                                              'franka_hw',
                                                                              'geometry_msgs',
                                                                              'hardware_interface',
                                                                              'libfranka',
                                                                              'message_generation',
                                                                              'message_runtime',
                                                                              'panda_moveit_config',
                                                                              'pluginlib',
                                                                              'realtime_tools',
                                                                              'roscpp',
                                                                              'rospy']),
                                                                 'description': 'franka_example_controllers provides example code for controlling Franka Emika research robots with ros_control',
                                                                 'license': 'Apache 2.0',
                                                                 'maintainers': ['Riccardo Polvara',
                                                                                 'Mohamed Sorour',
                                                                                 'Marc Hanheide'],
                                                                 'name': 'franka_example_controllers',
                                                                 'repository': 'franka_ros_lcas',
                                                                 'status': 'released'},
                                  'franka_gripper': {'authors': ['Franka Emika GmbH'],
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
                                                                  'catkin',
                                                                  'control_msgs',
                                                                  'libfranka',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'roscpp',
                                                                  'sensor_msgs',
                                                                  'xmlrpcpp']),
                                                     'description': 'This package implements the franka gripper of type Franka Hand for the use in ros',
                                                     'license': 'Apache 2.0',
                                                     'maintainers': ['Riccardo Polvara',
                                                                     'Mohamed Sorour',
                                                                     'Marc Hanheide'],
                                                     'name': 'franka_gripper',
                                                     'repository': 'franka_ros_lcas',
                                                     'status': 'released'},
                                  'franka_hw': {'authors': ['Franka Emika GmbH'],
                                                'deps': set(['catkin',
                                                             'controller_interface',
                                                             'franka_description',
                                                             'hardware_interface',
                                                             'joint_limits_interface',
                                                             'libfranka',
                                                             'roscpp',
                                                             'rostest',
                                                             'urdf']),
                                                'description': 'franka_hw provides hardware interfaces for using Franka Emika research robots with ros_control',
                                                'license': 'Apache 2.0',
                                                'maintainers': ['Riccardo Polvara',
                                                                'Mohamed Sorour',
                                                                'Marc Hanheide'],
                                                'name': 'franka_hw',
                                                'repository': 'franka_ros_lcas',
                                                'status': 'released'},
                                  'franka_msgs': {'authors': ['Franka Emika GmbH'],
                                                  'deps': set(['catkin',
                                                               'message_generation',
                                                               'message_runtime',
                                                               'std_msgs']),
                                                  'description': 'franka_msgs provides messages specific to Franka Emika research robots',
                                                  'license': 'Apache 2.0',
                                                  'maintainers': ['Riccardo Polvara',
                                                                  'Mohamed Sorour',
                                                                  'Marc Hanheide'],
                                                  'name': 'franka_msgs',
                                                  'repository': 'franka_ros_lcas',
                                                  'status': 'released'},
                                  'franka_ros': {'authors': ['Franka Emika GmbH'],
                                                 'deps': set(['catkin',
                                                              'franka_control',
                                                              'franka_description',
                                                              'franka_example_controllers',
                                                              'franka_gripper',
                                                              'franka_hw',
                                                              'franka_msgs',
                                                              'franka_visualization',
                                                              'panda_moveit_config']),
                                                 'description': 'franka_ros is a metapackage for all Franka Emika ROS packages',
                                                 'license': 'Apache 2.0',
                                                 'maintainers': ['Riccardo Polvara',
                                                                 'Mohamed Sorour',
                                                                 'Marc Hanheide'],
                                                 'name': 'franka_ros',
                                                 'repository': 'franka_ros_lcas',
                                                 'status': 'released'},
                                  'franka_visualization': {'authors': ['Franka Emika GmbH'],
                                                           'deps': set(['catkin',
                                                                        'franka_description',
                                                                        'libfranka',
                                                                        'roscpp',
                                                                        'sensor_msgs',
                                                                        'xacro']),
                                                           'description': 'This package contains visualization tools for Franka Emika.',
                                                           'license': 'Apache 2.0',
                                                           'maintainers': ['Riccardo Polvara',
                                                                           'Mohamed Sorour',
                                                                           'Marc Hanheide'],
                                                           'name': 'franka_visualization',
                                                           'repository': 'franka_ros_lcas',
                                                           'status': 'released'}},
                     'required_by_repositories': set([]),
                     'requires_repositories': set(['libfranka_lcas']),
                     'status': 'released',
                     'type': 'git',
                     'url': 'https://github.com/LCAS/franka_ros.git',
                     'version': 'kinetic-devel'},
 'fremen': {'external_dependencies': set(['actionlib',
                                          'actionlib_msgs',
                                          'catkin',
                                          'genmsg',
                                          'image_transport',
                                          'message_generation',
                                          'message_runtime',
                                          'move_base_msgs',
                                          'nav_msgs',
                                          'octomap',
                                          'octomap_server',
                                          'pcl_conversions',
                                          'pcl_ros',
                                          'roscpp',
                                          'rospy',
                                          'sensor_msgs',
                                          'std_msgs',
                                          'tf',
                                          'visualization_msgs']),
            'internal_dependencies': set(['fremenserver', 'mongodb_store']),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__fremen__ubuntu_xenial_amd64/',
            'packages': {'fremen2dgrid': {'authors': ['Tom Krajnik'],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'catkin',
                                                       'genmsg',
                                                       'message_runtime',
                                                       'nav_msgs',
                                                       'roscpp']),
                                          'description': "Fremen2dgrid is a tool for prediction of cells' occupancy of 2d grids based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.",
                                          'license': 'MIT',
                                          'maintainers': ['Tom Krajnik'],
                                          'name': 'fremen2dgrid',
                                          'repository': 'fremen',
                                          'status': 'released'},
                         'fremenarray': {'authors': ['Tom Krajnik'],
                                         'deps': set(['actionlib',
                                                      'actionlib_msgs',
                                                      'catkin',
                                                      'genmsg',
                                                      'message_runtime',
                                                      'roscpp']),
                                         'description': 'FremenArray is a tool for prediction of large arrays of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.',
                                         'license': 'MIT',
                                         'maintainers': ['Tom Krajnik'],
                                         'name': 'fremenarray',
                                         'repository': 'fremen',
                                         'status': 'released'},
                         'fremengrid': {'authors': ['Tom Krajnik'],
                                        'deps': set(['actionlib',
                                                     'actionlib_msgs',
                                                     'catkin',
                                                     'genmsg',
                                                     'image_transport',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'move_base_msgs',
                                                     'roscpp',
                                                     'rospy',
                                                     'sensor_msgs',
                                                     'std_msgs',
                                                     'tf',
                                                     'visualization_msgs']),
                                        'description': 'Frequency Map Enhanced 3D occupancy grid - non uniform Fourier transform version',
                                        'license': 'MIT',
                                        'maintainers': ['Tom Krajnik'],
                                        'name': 'fremengrid',
                                        'repository': 'fremen',
                                        'status': 'released'},
                         'fremenserver': {'authors': ['Tom Krajnik'],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'catkin',
                                                       'genmsg',
                                                       'message_runtime',
                                                       'roscpp']),
                                          'description': 'FremenServer is a tool for prediction of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.',
                                          'license': 'MIT',
                                          'maintainers': ['Tom Krajnik'],
                                          'name': 'fremenserver',
                                          'repository': 'fremen',
                                          'status': 'released'},
                         'froctomap': {'authors': ['Tom Krajnik'],
                                       'deps': set(['actionlib',
                                                    'actionlib_msgs',
                                                    'catkin',
                                                    'genmsg',
                                                    'message_generation',
                                                    'message_runtime',
                                                    'octomap',
                                                    'octomap_server',
                                                    'pcl_conversions',
                                                    'pcl_ros',
                                                    'roscpp',
                                                    'rospy',
                                                    'sensor_msgs',
                                                    'std_msgs',
                                                    'visualization_msgs']),
                                       'description': 'The FrOctoMap (Frequency Enhanced OctoMap) method allows for efficient volumetric representation of dynamic three-dimensional environments over long periods of time. It is based on combination of a well-established 3D mapping framework called Octomaps and an idea to model environment dynamics by its frequency spectrum (FreMeN) [3]. The proposed method allows not only for efficient representation, but also reliable prediction of the future states of dynamic three-dimensional environments.',
                                       'license': 'MIT',
                                       'maintainers': ['Tom Krajnik'],
                                       'name': 'froctomap',
                                       'repository': 'fremen',
                                       'status': 'released'},
                         'frongo': {'authors': '',
                                    'deps': set(['catkin',
                                                 'fremenserver',
                                                 'mongodb_store']),
                                    'description': 'The frongo package',
                                    'license': 'MIT',
                                    'maintainers': ['Jaime Pulido Fentanes'],
                                    'name': 'frongo',
                                    'repository': 'fremen',
                                    'status': 'released'},
                         'frongoweb': {'authors': '',
                                       'deps': set(['catkin',
                                                    'frongo',
                                                    'rospy']),
                                       'description': 'The frongoweb package',
                                       'license': 'MIT',
                                       'maintainers': ['Marc Hanheide'],
                                       'name': 'frongoweb',
                                       'repository': 'fremen',
                                       'status': 'released'}},
            'required_by_repositories': set(['strands_navigation']),
            'requires_repositories': set(['mongodb_store']),
            'status': 'released',
            'type': 'git',
            'url': 'https://github.com/strands-project/fremen.git',
            'version': 'master'},
 'gazebo_contact_monitor': {'external_dependencies': set(['catkin',
                                                          'roscpp',
                                                          'std_msgs']),
                            'internal_dependencies': set([]),
                            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__gazebo_contact_monitor__ubuntu_xenial_amd64/',
                            'packages': {'contact_monitor': {'authors': ['Manuel Fernandez-Carmona'],
                                                             'deps': set(['catkin',
                                                                          'roscpp',
                                                                          'std_msgs']),
                                                             'description': 'Monitors collisions in gazebo by checking (gazebo) topic /gazebo/default/physics/contacts" and then republishes into ROS the collision timestamp. To check that two models are colliding we provide a keyword for each models name. See launchfile for params',
                                                             'license': 'BSD',
                                                             'maintainers': ['Manuel Fernandez-Carmona'],
                                                             'name': 'contact_monitor',
                                                             'repository': 'gazebo_contact_monitor',
                                                             'status': 'released'}},
                            'required_by_repositories': set(['lcas_iliad',
                                                             'rasberry']),
                            'requires_repositories': set([]),
                            'status': 'released',
                            'type': 'git',
                            'url': 'https://github.com/LCAS/gazebo-contactMonitor.git',
                            'version': 'master'},
 'genjava': {'external_dependencies': set(['catkin',
                                           'genmsg',
                                           'rosjava_bootstrap',
                                           'rosjava_build_tools']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__genjava__ubuntu_xenial_amd64/',
             'packages': {'genjava': {'authors': ['Daniel Stonier'],
                                      'deps': set(['catkin',
                                                   'genmsg',
                                                   'rosjava_bootstrap',
                                                   'rosjava_build_tools']),
                                      'description': 'Java ROS message and service generators.',
                                      'license': 'BSD',
                                      'maintainers': ['Marc Hanheide'],
                                      'name': 'genjava',
                                      'repository': 'genjava',
                                      'status': 'released'}},
             'required_by_repositories': set(['coordination_oru_ros']),
             'requires_repositories': set([]),
             'status': 'released',
             'type': 'git',
             'url': 'https://github.com/LCAS/genjava.git',
             'version': 'kinetic'},
 'graph_map': {'external_dependencies': set(['angles',
                                             'catkin',
                                             'cmake_modules',
                                             'eigen_conversions',
                                             'genmsg',
                                             'geometry_msgs',
                                             'laser_geometry',
                                             'octomap',
                                             'pcl_conversions',
                                             'pcl_ros',
                                             'roscpp',
                                             'sensor_msgs',
                                             'tf',
                                             'tf2',
                                             'tf_conversions',
                                             'velodyne_msgs',
                                             'velodyne_pointcloud']),
               'internal_dependencies': set(['graph_map',
                                             'ndt_generic',
                                             'ndt_localization',
                                             'ndt_map',
                                             'ndt_offline',
                                             'ndt_registration',
                                             'ndt_rviz',
                                             'ndt_visualisation']),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graph_map__ubuntu_xenial_amd64/',
               'packages': {'graph_localization': {'authors': '',
                                                   'deps': set(['catkin',
                                                                'cmake_modules',
                                                                'eigen_conversions',
                                                                'genmsg',
                                                                'geometry_msgs',
                                                                'graph_map',
                                                                'laser_geometry',
                                                                'ndt_generic',
                                                                'ndt_localization',
                                                                'ndt_map',
                                                                'ndt_offline',
                                                                'ndt_registration',
                                                                'pcl_conversions',
                                                                'pcl_ros',
                                                                'roscpp',
                                                                'sensor_msgs',
                                                                'tf',
                                                                'tf_conversions']),
                                                   'description': 'The graph_localization package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Daniel Adolfsson'],
                                                   'name': 'graph_localization',
                                                   'repository': 'graph_map',
                                                   'status': 'released'},
                            'graph_map': {'authors': ['Daniel Adolfsson',
                                                      'Henrik Andreasson'],
                                          'deps': set(['catkin',
                                                       'cmake_modules',
                                                       'eigen_conversions',
                                                       'genmsg',
                                                       'geometry_msgs',
                                                       'laser_geometry',
                                                       'ndt_generic',
                                                       'ndt_localization',
                                                       'ndt_map',
                                                       'ndt_offline',
                                                       'ndt_registration',
                                                       'ndt_rviz',
                                                       'octomap',
                                                       'pcl_conversions',
                                                       'pcl_ros',
                                                       'roscpp',
                                                       'sensor_msgs',
                                                       'tf',
                                                       'tf_conversions',
                                                       'velodyne_msgs']),
                                          'description': 'The graph_map package',
                                          'license': 'TODO',
                                          'maintainers': ['Daniel Adolfsson'],
                                          'name': 'graph_map',
                                          'repository': 'graph_map',
                                          'status': 'released'},
                            'ndt_calibration': {'authors': ['Henrik Andreasson'],
                                                'deps': set(['angles',
                                                             'catkin',
                                                             'eigen_conversions',
                                                             'graph_map',
                                                             'ndt_generic',
                                                             'ndt_map',
                                                             'ndt_offline',
                                                             'ndt_registration',
                                                             'ndt_rviz',
                                                             'ndt_visualisation',
                                                             'pcl_conversions',
                                                             'pcl_ros',
                                                             'roscpp',
                                                             'tf',
                                                             'tf2',
                                                             'tf_conversions',
                                                             'velodyne_msgs',
                                                             'velodyne_pointcloud']),
                                                'description': 'The ndt_calibration package',
                                                'license': 'BSD',
                                                'maintainers': ['Henrik Andreasson',
                                                                'Todor Stoyanov'],
                                                'name': 'ndt_calibration',
                                                'repository': 'graph_map',
                                                'status': 'released'},
                            'ndt_evaluation': {'authors': '',
                                               'deps': set(['catkin',
                                                            'cmake_modules',
                                                            'pcl_ros',
                                                            'tf',
                                                            'tf_conversions']),
                                               'description': 'The ndt_evaluation package',
                                               'license': 'TODO',
                                               'maintainers': ['Henrik Andreasson'],
                                               'name': 'ndt_evaluation',
                                               'repository': 'graph_map',
                                               'status': 'released'}},
               'required_by_repositories': set([]),
               'requires_repositories': set(['ndt_core', 'ndt_tools']),
               'status': 'released',
               'type': 'git',
               'url': 'https://gitsvn-nt.oru.se/iliad/software/graph_map.git',
               'version': 'master'},
 'graspberry': {'external_dependencies': set(['control_msgs',
                                              'dynamic_reconfigure',
                                              'gazebo8_ros',
                                              'message_generation',
                                              'roscpp',
                                              'rospy',
                                              'rosserial',
                                              'sensor_msgs',
                                              'xacro']),
                'internal_dependencies': set(['graspberry_description',
                                              'thorvald_description',
                                              'thorvald_gazebo_plugins']),
                'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graspberry__ubuntu_xenial_amd64/',
                'packages': {'graspberry_description': {'authors': [],
                                                        'deps': set(['roscpp',
                                                                     'rospy',
                                                                     'thorvald_description',
                                                                     'xacro']),
                                                        'description': u'The graspberry_description package',
                                                        'license': 'TODO',
                                                        'maintainers': ['Sariah Mghames'],
                                                        'name': 'graspberry_description',
                                                        'repository': 'graspberry',
                                                        'status': 'source'},
                             'graspberry_gazebo': {'authors': [],
                                                   'deps': set(['control_msgs',
                                                                'dynamic_reconfigure',
                                                                'gazebo8_ros',
                                                                'graspberry_description',
                                                                'message_generation',
                                                                'roscpp',
                                                                'rospy',
                                                                'sensor_msgs',
                                                                'thorvald_gazebo_plugins']),
                                                   'description': u'The graspberry_gazebo package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Sariah Mghames'],
                                                   'name': 'graspberry_gazebo',
                                                   'repository': 'graspberry',
                                                   'status': 'source'},
                             'graspberry_robot': {'authors': [],
                                                  'deps': set(['control_msgs',
                                                               'dynamic_reconfigure',
                                                               'graspberry_description',
                                                               'message_generation',
                                                               'roscpp',
                                                               'rospy',
                                                               'rosserial',
                                                               'sensor_msgs']),
                                                  'description': u'The graspberry_robot package',
                                                  'license': 'TODO',
                                                  'maintainers': ['Pratik Somaiya'],
                                                  'name': 'graspberry_robot',
                                                  'repository': 'graspberry',
                                                  'status': 'source'}},
                'required_by_repositories': set([]),
                'requires_repositories': set(['thorvald']),
                'status': 'source',
                'type': 'git',
                'url': 'https://github.com/LCAS/GRASPberry.git',
                'version': 'master'},
 'iai_kinect2': {'external_dependencies': set(['catkin',
                                               'compressed_depth_image_transport',
                                               'compressed_image_transport',
                                               'cv_bridge',
                                               'depth_image_proc',
                                               'image_transport',
                                               'message_filters',
                                               'message_runtime',
                                               'nodelet',
                                               'roscpp',
                                               'rostime',
                                               'sensor_msgs',
                                               'std_msgs',
                                               'tf']),
                 'internal_dependencies': set(['kinect2_registration',
                                               'libfreenect2']),
                 'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iai_kinect2__ubuntu_xenial_amd64/',
                 'packages': {'iai_kinect2': {'authors': '',
                                              'deps': set(['catkin',
                                                           'kinect2_bridge',
                                                           'kinect2_calibration',
                                                           'kinect2_registration',
                                                           'kinect2_viewer']),
                                              'description': 'The iai_kinect2 metapackage',
                                              'license': 'Apache 2.0',
                                              'maintainers': ['Manuel Fernandez-Carmona'],
                                              'name': 'iai_kinect2',
                                              'repository': 'iai_kinect2',
                                              'status': 'released'},
                              'kinect2_bridge': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'compressed_depth_image_transport',
                                                              'cv_bridge',
                                                              'depth_image_proc',
                                                              'kinect2_registration',
                                                              'libfreenect2',
                                                              'message_filters',
                                                              'message_runtime',
                                                              'nodelet',
                                                              'roscpp',
                                                              'rostime',
                                                              'sensor_msgs',
                                                              'std_msgs',
                                                              'tf']),
                                                 'description': 'The kinect2_bridge package',
                                                 'license': 'Apache 2.0',
                                                 'maintainers': ['Manuel Fernandez-Carmona'],
                                                 'name': 'kinect2_bridge',
                                                 'repository': 'iai_kinect2',
                                                 'status': 'released'},
                              'kinect2_calibration': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'compressed_depth_image_transport',
                                                                   'compressed_image_transport',
                                                                   'cv_bridge',
                                                                   'image_transport',
                                                                   'kinect2_bridge',
                                                                   'message_filters',
                                                                   'message_runtime',
                                                                   'roscpp',
                                                                   'rostime',
                                                                   'sensor_msgs',
                                                                   'std_msgs']),
                                                      'description': 'The kinect2_calibration package',
                                                      'license': 'Apache 2.0',
                                                      'maintainers': ['Manuel Fernandez-Carmona'],
                                                      'name': 'kinect2_calibration',
                                                      'repository': 'iai_kinect2',
                                                      'status': 'released'},
                              'kinect2_registration': {'authors': '',
                                                       'deps': set(['catkin',
                                                                    'cv_bridge',
                                                                    'roscpp']),
                                                       'description': 'The kinect2_registration package',
                                                       'license': 'Apache 2.0',
                                                       'maintainers': ['Manuel Fernandez-Carmona'],
                                                       'name': 'kinect2_registration',
                                                       'repository': 'iai_kinect2',
                                                       'status': 'released'},
                              'kinect2_viewer': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'compressed_depth_image_transport',
                                                              'compressed_image_transport',
                                                              'cv_bridge',
                                                              'image_transport',
                                                              'kinect2_bridge',
                                                              'message_filters',
                                                              'message_runtime',
                                                              'roscpp',
                                                              'rostime',
                                                              'sensor_msgs',
                                                              'std_msgs']),
                                                 'description': 'The kinect2_viewer package',
                                                 'license': 'Apache 2.0',
                                                 'maintainers': ['Manuel Fernandez-Carmona'],
                                                 'name': 'kinect2_viewer',
                                                 'repository': 'iai_kinect2',
                                                 'status': 'released'}},
                 'required_by_repositories': set([]),
                 'requires_repositories': set(['libfreenect2']),
                 'status': 'released',
                 'type': 'git',
                 'url': 'https://github.com/LCAS/iai_kinect2.git',
                 'version': 'master'},
 'iliad_distribution': {'external_dependencies': set(['catkin']),
                        'internal_dependencies': set(['persistent_topics',
                                                      'rosduct']),
                        'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_distribution__ubuntu_xenial_amd64/',
                        'packages': {'iliad_launch_system': {'authors': '',
                                                             'deps': set(['catkin',
                                                                          'persistent_topics',
                                                                          'rosduct']),
                                                             'description': 'The iliad_launch_system package',
                                                             'license': 'BSD',
                                                             'maintainers': ['Marc Hanheide'],
                                                             'name': 'iliad_launch_system',
                                                             'repository': 'iliad_distribution',
                                                             'status': 'released'}},
                        'required_by_repositories': set([]),
                        'requires_repositories': set(['persistent_topics',
                                                      'rosduct']),
                        'status': 'released',
                        'type': 'git',
                        'url': 'https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git',
                        'version': 'master'},
 'iliad_execution': {'external_dependencies': set(['catkin', 'rospy']),
                     'internal_dependencies': set(['mdp_plan_exec',
                                                   'scheduler',
                                                   'strands_navigation_msgs',
                                                   'task_executor',
                                                   'topological_navigation',
                                                   'topological_rviz_tools',
                                                   'topological_utils']),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_execution__ubuntu_xenial_amd64/',
                     'packages': {'iliad_executive': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'mdp_plan_exec',
                                                                   'rospy',
                                                                   'scheduler',
                                                                   'task_executor']),
                                                      'description': 'The iliad_executive package',
                                                      'license': 'TODO',
                                                      'maintainers': ['marc'],
                                                      'name': 'iliad_executive',
                                                      'repository': 'iliad_execution',
                                                      'status': 'released'},
                                  'iliad_topological': {'authors': '',
                                                        'deps': set(['catkin',
                                                                     'rospy',
                                                                     'strands_navigation_msgs',
                                                                     'topological_navigation',
                                                                     'topological_rviz_tools',
                                                                     'topological_utils']),
                                                        'description': 'The iliad_topological package',
                                                        'license': 'TODO',
                                                        'maintainers': ['marc'],
                                                        'name': 'iliad_topological',
                                                        'repository': 'iliad_execution',
                                                        'status': 'released'}},
                     'required_by_repositories': set([]),
                     'requires_repositories': set(['strands_executive',
                                                   'strands_navigation']),
                     'status': 'released',
                     'type': 'git',
                     'url': 'https://gitsvn-nt.oru.se/iliad/software/iliad_execution.git',
                     'version': 'master'},
 'iliad_human_perception': {'external_dependencies': set(['catkin',
                                                          'compressed_image_transport',
                                                          'image_geometry',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'multimaster_fkie',
                                                          'nav_msgs',
                                                          'openni2_launch',
                                                          'rosbag',
                                                          'roscpp',
                                                          'rospy',
                                                          'rospy_message_converter',
                                                          'std_msgs',
                                                          'tf',
                                                          'velodyne_pointcloud']),
                            'internal_dependencies': set(['cititruck_description',
                                                          'spencer_detected_person_association',
                                                          'spencer_tracking_msgs',
                                                          'spencer_tracking_utils',
                                                          'srl_laser_segmentation',
                                                          'srl_nearest_neighbor_tracker']),
                            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_human_perception__ubuntu_xenial_amd64/',
                            'packages': {'iliad_human_perception_launch': {'authors': '',
                                                                           'deps': set(['catkin',
                                                                                        'cititruck_description',
                                                                                        'compressed_image_transport',
                                                                                        'multimaster_fkie',
                                                                                        'openni2_launch',
                                                                                        'rospy_message_converter',
                                                                                        'spencer_detected_person_association',
                                                                                        'spencer_tracking_msgs',
                                                                                        'spencer_tracking_utils',
                                                                                        'srl_nearest_neighbor_tracker',
                                                                                        'velodyne_pointcloud']),
                                                                           'description': 'Launch files for human perception in ILIAD',
                                                                           'license': 'ILIAD-internal use only',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'iliad_human_perception_launch',
                                                                           'repository': 'iliad_human_perception',
                                                                           'status': 'released'},
                                         'iliad_leg_tracker': {'authors': '',
                                                               'deps': set(['catkin',
                                                                            'image_geometry',
                                                                            'message_generation',
                                                                            'message_runtime',
                                                                            'nav_msgs',
                                                                            'rosbag',
                                                                            'roscpp',
                                                                            'rospy',
                                                                            'spencer_tracking_msgs',
                                                                            'srl_laser_segmentation',
                                                                            'std_msgs',
                                                                            'tf']),
                                                               'description': 'The iliad_leg_tracker package',
                                                               'license': 'TODO',
                                                               'maintainers': ['Timm Linder'],
                                                               'name': 'iliad_leg_tracker',
                                                               'repository': 'iliad_human_perception',
                                                               'status': 'released'}},
                            'required_by_repositories': set([]),
                            'requires_repositories': set(['oru_navigation',
                                                          'spencer_people_tracking']),
                            'status': 'released',
                            'type': 'git',
                            'url': 'https://gitsvn-nt.oru.se/iliad/software/iliad_human_perception.git',
                            'version': 'master'},
 'iliad_sandbox': {'external_dependencies': set([]),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_sandbox__ubuntu_xenial_amd64/',
                   'packages': {'iliad_sandbox': {'authors': [],
                                                  'deps': set([]),
                                                  'description': u'The iliad_sandbox package',
                                                  'license': 'TODO',
                                                  'maintainers': ['marc'],
                                                  'name': 'iliad_sandbox',
                                                  'repository': 'iliad_sandbox',
                                                  'status': 'source'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set([]),
                   'status': 'source',
                   'type': 'git',
                   'url': 'https://gitsvn-nt.oru.se/iliad/software/private_sandbox.git',
                   'version': 'master'},
 'iliad_smp': {'external_dependencies': set(['angles',
                                             'base_local_planner',
                                             'catkin',
                                             'costmap_2d',
                                             'geometry_msgs',
                                             'jsk_recognition_msgs',
                                             'message_generation',
                                             'message_runtime',
                                             'nav_core',
                                             'nav_msgs',
                                             'ompl',
                                             'pluginlib',
                                             'roscpp',
                                             'std_msgs',
                                             'tf',
                                             'visualization_msgs']),
               'internal_dependencies': set(['cliffmap_ros',
                                             'ompl_mod_objectives',
                                             'orunav_conversions',
                                             'orunav_generic',
                                             'orunav_geometry',
                                             'orunav_msgs',
                                             'orunav_rviz',
                                             'steering_functions']),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smp__ubuntu_xenial_amd64/',
               'packages': {'iliad_smp_global_planner': {'authors': '',
                                                         'deps': set(['angles',
                                                                      'base_local_planner',
                                                                      'catkin',
                                                                      'cliffmap_ros',
                                                                      'costmap_2d',
                                                                      'geometry_msgs',
                                                                      'jsk_recognition_msgs',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'nav_core',
                                                                      'nav_msgs',
                                                                      'ompl',
                                                                      'ompl_mod_objectives',
                                                                      'orunav_conversions',
                                                                      'orunav_generic',
                                                                      'orunav_geometry',
                                                                      'orunav_msgs',
                                                                      'orunav_rviz',
                                                                      'pluginlib',
                                                                      'roscpp',
                                                                      'std_msgs',
                                                                      'steering_functions',
                                                                      'tf',
                                                                      'visualization_msgs']),
                                                         'description': 'The iliad_smp_global_planner package',
                                                         'license': 'Proprietary',
                                                         'maintainers': ['Luigi.Palmieri'],
                                                         'name': 'iliad_smp_global_planner',
                                                         'repository': 'iliad_smp',
                                                         'status': 'released'}},
               'required_by_repositories': set([]),
               'requires_repositories': set(['mod_ros',
                                             'ompl_planners',
                                             'oru_navigation',
                                             'steering_functions']),
               'status': 'released',
               'type': 'git',
               'url': 'https://gitsvn-nt.oru.se/palmieri/iliad_smp.git',
               'version': 'master'},
 'iliad_smu_package': {'external_dependencies': set(['eigen_conversions',
                                                     'geometry_msgs',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'roscpp',
                                                     'rospy',
                                                     'speed_optimization_pkg',
                                                     'std_msgs',
                                                     'tf',
                                                     'tf_conversions',
                                                     'trajectory_msgs']),
                       'internal_dependencies': set(['spencer_tracking_msgs']),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smu_package__ubuntu_xenial_amd64/',
                       'packages': {'smu_pkg': {'authors': [],
                                                'deps': set(['eigen_conversions',
                                                             'geometry_msgs',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'roscpp',
                                                             'rospy',
                                                             'speed_optimization_pkg',
                                                             'spencer_tracking_msgs',
                                                             'std_msgs',
                                                             'tf',
                                                             'tf_conversions',
                                                             'trajectory_msgs']),
                                                'description': u'The smu_pkg package',
                                                'license': 'BSD',
                                                'maintainers': ['Mazin Hamad'],
                                                'name': 'smu_pkg',
                                                'repository': 'iliad_smu_package',
                                                'status': 'source'}},
                       'required_by_repositories': set([]),
                       'requires_repositories': set(['spencer_people_tracking']),
                       'status': 'source',
                       'type': 'git',
                       'url': 'https://gitsvn-nt.oru.se/mazin_hamad/iliad_smu_package.git',
                       'version': 'master'},
 'kmo_interfaces': {'external_dependencies': set(['catkin',
                                                  'cmake_modules',
                                                  'message_generation',
                                                  'nav_msgs',
                                                  'rosbag',
                                                  'rosconsole',
                                                  'roscpp',
                                                  'std_msgs',
                                                  'tf',
                                                  'tf_conversions',
                                                  'visualization_msgs']),
                    'internal_dependencies': set(['kmo_cpi_interface',
                                                  'orunav_generic',
                                                  'orunav_msgs',
                                                  'orunav_rviz']),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__kmo_interfaces__ubuntu_xenial_amd64/',
                    'packages': {'kmo_cpi_interface': {'authors': '',
                                                       'deps': set(['catkin',
                                                                    'roscpp']),
                                                       'description': 'The kmo_cpi_interface package, will use the CPI socket to communicate with the VMC500/CVC600 unit.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Henrik Andreasson'],
                                                       'name': 'kmo_cpi_interface',
                                                       'repository': 'kmo_interfaces',
                                                       'status': 'released'},
                                 'kmo_fork_control': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'cmake_modules',
                                                                   'kmo_cpi_interface',
                                                                   'orunav_generic',
                                                                   'orunav_msgs',
                                                                   'orunav_rviz',
                                                                   'roscpp',
                                                                   'std_msgs']),
                                                      'description': 'The kmo_fork_control package',
                                                      'license': 'TODO',
                                                      'maintainers': ['Henrik Andreasson'],
                                                      'name': 'kmo_fork_control',
                                                      'repository': 'kmo_interfaces',
                                                      'status': 'released'},
                                 'kmo_navserver': {'authors': '',
                                                   'deps': set(['catkin',
                                                                'cmake_modules',
                                                                'message_generation',
                                                                'nav_msgs',
                                                                'rosbag',
                                                                'rosconsole',
                                                                'roscpp',
                                                                'std_msgs',
                                                                'tf',
                                                                'tf_conversions',
                                                                'visualization_msgs']),
                                                   'description': 'A ROS driver for the VMC500/CVC600 unit.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Henrik Andreasson'],
                                                   'name': 'kmo_navserver',
                                                   'repository': 'kmo_interfaces',
                                                   'status': 'released'},
                                 'sick_s3x': {'authors': '',
                                              'deps': set(['catkin',
                                                           'roscpp',
                                                           'tf']),
                                              'description': "The sick_s3x package - origin from the university of Bonn. Don't recall why we have our own version",
                                              'license': 'TODO',
                                              'maintainers': ['Henrik Andreasson'],
                                              'name': 'sick_s3x',
                                              'repository': 'kmo_interfaces',
                                              'status': 'released'},
                                 'vmc_navserver': {'authors': '',
                                                   'deps': set(['catkin',
                                                                'cmake_modules',
                                                                'message_generation',
                                                                'std_msgs']),
                                                   'description': "Old message types from the 'old' vmc_navserver package.",
                                                   'license': 'BSD',
                                                   'maintainers': ['Henrik Andreasson'],
                                                   'name': 'vmc_navserver',
                                                   'repository': 'kmo_interfaces',
                                                   'status': 'released'}},
                    'required_by_repositories': set([]),
                    'requires_repositories': set(['oru_navigation']),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://gitsvn-nt.oru.se/marc-hanheide/kmo_interfaces.git',
                    'version': 'master'},
 'lcas_iliad': {'external_dependencies': set(['base_local_planner',
                                              'cmake_modules',
                                              'costmap_2d',
                                              'driver_base',
                                              'gazebo8',
                                              'gazebo8_plugins',
                                              'gazebo8_ros',
                                              'geometry_msgs',
                                              'joy',
                                              'kvaser-libcan',
                                              'nav_core',
                                              'nav_msgs',
                                              'pluginlib',
                                              'roscpp',
                                              'rospy',
                                              'rqt_ez_publisher',
                                              'teleop_twist_joy',
                                              'tf',
                                              'tf2',
                                              'tf2_geometry_msgs']),
                'internal_dependencies': set(['contact_monitor',
                                              'orunav_conversions',
                                              'orunav_generic',
                                              'orunav_geometry',
                                              'orunav_msgs']),
                'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad__ubuntu_xenial_amd64/',
                'packages': {'gazebo_plugin_actor_collision': {'authors': ['Manuel Fernandez-Carmona'],
                                                               'deps': set(['gazebo8',
                                                                            'gazebo8_plugins',
                                                                            'gazebo8_ros',
                                                                            'roscpp']),
                                                               'description': u'Gazebo plugin based on actor_collisions example in gazebo repo.\n    See\n    https://bitbucket.org/osrf/gazebo/src/56a38a853d94a21529218f094786ac1ad3b398a6/examples/plugins/actor_collisions/?at=gazebo8_8.6.0',
                                                               'license': 'BSD',
                                                               'maintainers': ['Manuel Fernandez-Carmona'],
                                                               'name': 'gazebo_plugin_actor_collision',
                                                               'repository': 'lcas_iliad',
                                                               'status': 'source'},
                             'iliad_base_simulation': {'authors': ['Manuel Fernandez-Carmona'],
                                                       'deps': set(['contact_monitor']),
                                                       'description': u'Gazebo world configurations and simulated forklifts used in other packages.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Manuel Fernandez-Carmona'],
                                                       'name': 'iliad_base_simulation',
                                                       'repository': 'lcas_iliad',
                                                       'status': 'source'},
                             'iliad_citi_controller': {'authors': ['Manuel Fernandez-Carmona'],
                                                       'deps': set(['cmake_modules',
                                                                    'geometry_msgs',
                                                                    'joy',
                                                                    'kvaser-libcan',
                                                                    'roscpp',
                                                                    'teleop_twist_joy']),
                                                       'description': u'cititruck driver for manual control',
                                                       'license': 'BSD',
                                                       'maintainers': ['Manuel Fernandez-Carmona'],
                                                       'name': 'iliad_citi_controller',
                                                       'repository': 'lcas_iliad',
                                                       'status': 'source'},
                             'iliad_dynamic_constraints': {'authors': ['Manuel Fernandez-Carmona'],
                                                           'deps': set(['driver_base',
                                                                        'orunav_msgs',
                                                                        'roscpp',
                                                                        'rospy',
                                                                        'rqt_ez_publisher']),
                                                           'description': u'Contains several works regarding local alterations of speeds or constraints. \n  dynamic_constraints_node.py captures trajectories from the execution node to the controller node and changes spatial and speed constraints. \n  QSR2constraints_node.py analyzes and plots in rviz current qtc state and publishes speed restrictions based on those.\n  QTCplot.py forks QSR2constraints_node state calculus and plotting.',
                                                           'license': 'BSD',
                                                           'maintainers': ['Manuel Fernandez-Carmona'],
                                                           'name': 'iliad_dynamic_constraints',
                                                           'repository': 'lcas_iliad',
                                                           'status': 'source'},
                             'iliad_oru_local_planner': {'authors': ['Manuel Fernandez-Carmona'],
                                                         'deps': set(['base_local_planner',
                                                                      'costmap_2d',
                                                                      'geometry_msgs',
                                                                      'nav_core',
                                                                      'nav_msgs',
                                                                      'orunav_conversions',
                                                                      'orunav_generic',
                                                                      'orunav_geometry',
                                                                      'orunav_msgs',
                                                                      'pluginlib',
                                                                      'roscpp',
                                                                      'tf',
                                                                      'tf2',
                                                                      'tf2_geometry_msgs']),
                                                         'description': u'Uses ROS local planners to perform local changes to orunav trajectories.',
                                                         'license': 'BSD',
                                                         'maintainers': ['Manuel Fernandez-Carmona'],
                                                         'name': 'iliad_oru_local_planner',
                                                         'repository': 'lcas_iliad',
                                                         'status': 'source'}},
                'required_by_repositories': set([]),
                'requires_repositories': set(['gazebo_contact_monitor',
                                              'oru_navigation']),
                'status': 'source',
                'type': 'git',
                'url': 'https://github.com/LCAS/iliad.git',
                'version': 'master'},
 'lcas_iliad_experiments': {'external_dependencies': set(['base_local_planner',
                                                          'cv_bridge',
                                                          'diagnostic_msgs',
                                                          'dynamic_reconfigure',
                                                          'gazebo8',
                                                          'gazebo8_ros',
                                                          'geometry_msgs',
                                                          'global_planner',
                                                          'grid_map_cv',
                                                          'grid_map_loader',
                                                          'grid_map_msgs',
                                                          'grid_map_ros',
                                                          'grid_map_visualization',
                                                          'jsk_rviz_plugins',
                                                          'map_server',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'move_base',
                                                          'nav_core',
                                                          'nav_msgs',
                                                          'pluginlib',
                                                          'robot_pose_publisher',
                                                          'roscpp',
                                                          'rospy',
                                                          'sensor_msgs',
                                                          'std_msgs',
                                                          'std_srvs',
                                                          'teb_local_planner',
                                                          'tf',
                                                          'tf2_geometry_msgs',
                                                          'tf2_ros']),
                            'internal_dependencies': set(['bayes_people_tracker',
                                                          'orunav_generic',
                                                          'orunav_msgs',
                                                          'qsr_lib',
                                                          'spencer_bagfile_tools',
                                                          'spencer_control_msgs',
                                                          'spencer_detected_person_association',
                                                          'spencer_detected_person_conversion',
                                                          'spencer_diagnostics',
                                                          'spencer_group_tracking',
                                                          'spencer_human_attribute_msgs',
                                                          'spencer_leg_detector_wrapper',
                                                          'spencer_people_tracking_launch',
                                                          'spencer_perception_mocks',
                                                          'spencer_social_relation_msgs',
                                                          'spencer_social_relations',
                                                          'spencer_tracking_metrics',
                                                          'spencer_tracking_msgs',
                                                          'spencer_tracking_rviz_plugin',
                                                          'spencer_tracking_utils',
                                                          'spencer_vision_msgs']),
                            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad_experiments__ubuntu_xenial_amd64/',
                            'packages': {'constrain_maps': {'authors': [],
                                                            'deps': set(['cv_bridge',
                                                                         'geometry_msgs',
                                                                         'grid_map_cv',
                                                                         'grid_map_loader',
                                                                         'grid_map_msgs',
                                                                         'grid_map_ros',
                                                                         'grid_map_visualization',
                                                                         'orunav_msgs',
                                                                         'roscpp',
                                                                         'sensor_msgs',
                                                                         'tf']),
                                                            'description': u'The constrain_maps package',
                                                            'license': 'TODO',
                                                            'maintainers': ['mfernandezcarmona'],
                                                            'name': 'constrain_maps',
                                                            'repository': 'lcas_iliad_experiments',
                                                            'status': 'source'},
                                         'gazebo_plugin_binary_contact': {'authors': ['Manuel Fernandez-Carmona'],
                                                                          'deps': set(['diagnostic_msgs',
                                                                                       'dynamic_reconfigure',
                                                                                       'gazebo8',
                                                                                       'gazebo8_ros',
                                                                                       'geometry_msgs',
                                                                                       'message_generation',
                                                                                       'message_runtime',
                                                                                       'nav_msgs',
                                                                                       'roscpp',
                                                                                       'std_msgs',
                                                                                       'std_srvs',
                                                                                       'tf']),
                                                                          'description': u'Gazebo  basic binary contact sensor.',
                                                                          'license': 'BSD',
                                                                          'maintainers': ['Manuel Fernandez-Carmona'],
                                                                          'name': 'gazebo_plugin_binary_contact',
                                                                          'repository': 'lcas_iliad_experiments',
                                                                          'status': 'source'},
                                         'hri_simulation': {'authors': [],
                                                            'deps': set(['global_planner',
                                                                         'jsk_rviz_plugins',
                                                                         'map_server',
                                                                         'move_base',
                                                                         'robot_pose_publisher',
                                                                         'spencer_bagfile_tools',
                                                                         'spencer_control_msgs',
                                                                         'spencer_detected_person_association',
                                                                         'spencer_detected_person_conversion',
                                                                         'spencer_diagnostics',
                                                                         'spencer_group_tracking',
                                                                         'spencer_human_attribute_msgs',
                                                                         'spencer_leg_detector_wrapper',
                                                                         'spencer_people_tracking_launch',
                                                                         'spencer_perception_mocks',
                                                                         'spencer_social_relation_msgs',
                                                                         'spencer_social_relations',
                                                                         'spencer_tracking_metrics',
                                                                         'spencer_tracking_msgs',
                                                                         'spencer_tracking_rviz_plugin',
                                                                         'spencer_tracking_utils',
                                                                         'spencer_vision_msgs',
                                                                         'teb_local_planner']),
                                                            'description': u'Simulations to test strands HRI navigation using spencer trackers on iliad',
                                                            'license': 'TODO',
                                                            'maintainers': ['Manuel'],
                                                            'name': 'hri_simulation',
                                                            'repository': 'lcas_iliad_experiments',
                                                            'status': 'source'},
                                         'iliad_global_planner': {'authors': [],
                                                                  'deps': set(['base_local_planner',
                                                                               'geometry_msgs',
                                                                               'nav_core',
                                                                               'orunav_generic',
                                                                               'orunav_msgs',
                                                                               'pluginlib',
                                                                               'roscpp',
                                                                               'tf2_geometry_msgs',
                                                                               'tf2_ros']),
                                                                  'description': u'A simple planner based on iliad_smp-planner that embeds iliad_smp into a ROS global Planner.',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Manuel F. Carmona'],
                                                                  'name': 'iliad_global_planner',
                                                                  'repository': 'lcas_iliad_experiments',
                                                                  'status': 'source'},
                                         'iliad_human_local_navigation': {'authors': [],
                                                                          'deps': set(['bayes_people_tracker',
                                                                                       'dynamic_reconfigure',
                                                                                       'geometry_msgs',
                                                                                       'message_generation',
                                                                                       'nav_msgs',
                                                                                       'qsr_lib',
                                                                                       'rospy',
                                                                                       'sensor_msgs',
                                                                                       'spencer_tracking_msgs',
                                                                                       'std_msgs']),
                                                                          'description': u'The iliad_human_local_navigation package',
                                                                          'license': 'TODO',
                                                                          'maintainers': ['Tejas Parekh'],
                                                                          'name': 'iliad_human_local_navigation',
                                                                          'repository': 'lcas_iliad_experiments',
                                                                          'status': 'source'},
                                         'nav_simulation': {'authors': [],
                                                            'deps': set([]),
                                                            'description': u'Iliad simulations with different navigation stacks',
                                                            'license': 'TODO',
                                                            'maintainers': ['Manuel'],
                                                            'name': 'nav_simulation',
                                                            'repository': 'lcas_iliad_experiments',
                                                            'status': 'source'},
                                         'taros19_experiments': {'authors': [],
                                                                 'deps': set([]),
                                                                 'description': u'Collection of launchers for TAROS19 experiments',
                                                                 'license': 'TODO',
                                                                 'maintainers': ['Manuel'],
                                                                 'name': 'taros19_experiments',
                                                                 'repository': 'lcas_iliad_experiments',
                                                                 'status': 'source'}},
                            'required_by_repositories': set([]),
                            'requires_repositories': set(['oru_navigation',
                                                          'spencer_people_tracking',
                                                          'strands_perception_people',
                                                          'strands_qsr_lib']),
                            'status': 'source',
                            'type': 'git',
                            'url': 'https://github.com/LCAS/iliad_experimental.git',
                            'version': 'master'},
 'lcas_nav_branch': {'external_dependencies': set(['base_local_planner',
                                                   'catkin',
                                                   'cmake_modules',
                                                   'costmap_2d',
                                                   'dynamic_reconfigure',
                                                   'nav_core',
                                                   'nav_msgs',
                                                   'pcl_conversions',
                                                   'pluginlib',
                                                   'roscpp',
                                                   'tf']),
                     'internal_dependencies': set([]),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_nav_branch__ubuntu_xenial_amd64/',
                     'packages': {'dwa_local_planner_constraint': {'authors': ['Eitan Marder-Eppstein',
                                                                               'contradict@gmail.com'],
                                                                   'deps': set(['base_local_planner',
                                                                                'catkin',
                                                                                'cmake_modules',
                                                                                'costmap_2d',
                                                                                'dynamic_reconfigure',
                                                                                'nav_core',
                                                                                'nav_msgs',
                                                                                'pcl_conversions',
                                                                                'pluginlib',
                                                                                'roscpp',
                                                                                'tf']),
                                                                   'description': "This package provides an implementation of the Dynamic Window Approach to local robot navigation on a plane. Given a global plan to follow and a costmap, the local planner produces velocity commands to send to a mobile base. This package supports any robot who's footprint can be represented as a convex polygon or cicrle, and exposes its configuration as ROS parameters that can be set in a launch file. The parameters for this planner are also dynamically reconfigurable. This package's ROS wrapper adheres to the BaseLocalPlanner interface specified in the",
                                                                   'license': 'BSD',
                                                                   'maintainers': ['Marc Hanheide'],
                                                                   'name': 'dwa_local_planner_constraint',
                                                                   'repository': 'lcas_nav_branch',
                                                                   'status': 'released'}},
                     'required_by_repositories': set([]),
                     'requires_repositories': set([]),
                     'status': 'released',
                     'type': 'git',
                     'url': 'https://github.com/strands-project/navigation.git',
                     'version': 'han_dwa_only_kinetic'},
 'lcas_teaching': {'external_dependencies': set(['catkin',
                                                 'geometry_msgs',
                                                 'kobuki_gazebo_plugins',
                                                 'kobuki_msgs',
                                                 'rospy',
                                                 'std_srvs',
                                                 'turtlebot',
                                                 'turtlebot_bringup',
                                                 'turtlebot_create',
                                                 'turtlebot_dashboard',
                                                 'turtlebot_interactive_markers',
                                                 'turtlebot_msgs',
                                                 'turtlebot_rviz_launchers']),
                   'internal_dependencies': set(['turtlebot_apps',
                                                 'turtlebot_gazebo',
                                                 'turtlebot_stdr']),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_teaching__ubuntu_xenial_amd64/',
                   'packages': {'uol_cmp3103m': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'kobuki_gazebo_plugins',
                                                              'uol_turtlebot_simulator']),
                                                 'description': 'The uol_cmp3103m package',
                                                 'license': 'MIT',
                                                 'maintainers': ['Marc Hanheide'],
                                                 'name': 'uol_cmp3103m',
                                                 'repository': 'lcas_teaching',
                                                 'status': 'released'},
                                'uol_rpi_tbot': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'turtlebot_bringup']),
                                                 'description': 'The uol_rpi_tbot package',
                                                 'license': 'MIT',
                                                 'maintainers': ['Marc Hanheide'],
                                                 'name': 'uol_rpi_tbot',
                                                 'repository': 'lcas_teaching',
                                                 'status': 'released'},
                                'uol_turtlebot_common': {'authors': '',
                                                         'deps': set(['catkin',
                                                                      'geometry_msgs',
                                                                      'kobuki_msgs',
                                                                      'rospy',
                                                                      'std_srvs',
                                                                      'turtlebot',
                                                                      'turtlebot_apps',
                                                                      'turtlebot_create',
                                                                      'turtlebot_dashboard',
                                                                      'turtlebot_gazebo',
                                                                      'turtlebot_interactive_markers',
                                                                      'turtlebot_msgs',
                                                                      'turtlebot_rviz_launchers']),
                                                         'description': 'The uol_turtlebot_common package',
                                                         'license': 'MIT',
                                                         'maintainers': ['cdondrup'],
                                                         'name': 'uol_turtlebot_common',
                                                         'repository': 'lcas_teaching',
                                                         'status': 'released'},
                                'uol_turtlebot_simulator': {'authors': ['Christian Dondrup'],
                                                            'deps': set(['catkin',
                                                                         'kobuki_gazebo_plugins',
                                                                         'turtlebot_apps',
                                                                         'turtlebot_gazebo',
                                                                         'turtlebot_rviz_launchers',
                                                                         'turtlebot_stdr']),
                                                            'description': 'The uol_turtlebot_simulator package',
                                                            'license': 'TODO',
                                                            'maintainers': ['Christian Dondrup'],
                                                            'name': 'uol_turtlebot_simulator',
                                                            'repository': 'lcas_teaching',
                                                            'status': 'released'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set(['turtlebot_apps',
                                                 'turtlebot_simulator']),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/teaching.git',
                   'version': 'kinetic'},
 'libfranka_lcas': {'external_dependencies': set(['catkin',
                                                  'eigen',
                                                  'libpoco-dev']),
                    'internal_dependencies': set([]),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfranka_lcas__ubuntu_xenial_amd64/',
                    'packages': {'libfranka': {'authors': ['Franka Emika GmbH'],
                                               'deps': set(['catkin',
                                                            'eigen',
                                                            'libpoco-dev']),
                                               'description': u'libfranka is a C++ library for Franka Emika research robots',
                                               'license': 'Apache 2.0',
                                               'maintainers': ['Marc Hanheide',
                                                               'Aravinda Srinivasan'],
                                               'name': 'libfranka',
                                               'repository': 'libfranka_lcas',
                                               'status': 'source'}},
                    'required_by_repositories': set(['franka_ros_lcas',
                                                     'ncnr_uol']),
                    'requires_repositories': set([]),
                    'status': 'source',
                    'type': 'git',
                    'url': 'https://github.com/LCAS/libfranka.git',
                    'version': '0.5.0-aysnc'},
 'libfreenect2': {'external_dependencies': set([]),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfreenect2__ubuntu_xenial_amd64/',
                  'packages': {'libfreenect2': {'authors': '',
                                                'deps': set([]),
                                                'description': 'libfreenect2 as a ros package',
                                                'license': 'Apache 2.0',
                                                'maintainers': ['Manuel Fernandez-Carmona'],
                                                'name': 'libfreenect2',
                                                'repository': 'libfreenect2',
                                                'status': 'released'}},
                  'required_by_repositories': set(['iai_kinect2']),
                  'requires_repositories': set([]),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/LCAS/libfreenect2.git',
                  'version': 'master'},
 'lidar_object_detection': {'external_dependencies': set(['catkin',
                                                          'cv_bridge',
                                                          'eigen_conversions',
                                                          'geometry_msgs',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'nav_msgs',
                                                          'pcl_conversions',
                                                          'pcl_ros',
                                                          'roscpp',
                                                          'sensor_msgs',
                                                          'std_msgs',
                                                          'tf_conversions',
                                                          'visualization_msgs']),
                            'internal_dependencies': set([]),
                            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lidar_object_detection__ubuntu_xenial_amd64/',
                            'packages': {'lidar_object_detection': {'authors': '',
                                                                    'deps': set(['catkin',
                                                                                 'cv_bridge',
                                                                                 'eigen_conversions',
                                                                                 'geometry_msgs',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'nav_msgs',
                                                                                 'pcl_conversions',
                                                                                 'pcl_ros',
                                                                                 'roscpp',
                                                                                 'sensor_msgs',
                                                                                 'std_msgs',
                                                                                 'tf_conversions',
                                                                                 'visualization_msgs']),
                                                                    'description': 'Light-weight real-time high-accuracy point cloud clustering.',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Zhi Yan',
                                                                                    'Li Sun'],
                                                                    'name': 'lidar_object_detection',
                                                                    'repository': 'lidar_object_detection',
                                                                    'status': 'released'}},
                            'required_by_repositories': set([]),
                            'requires_repositories': set([]),
                            'status': 'released',
                            'type': 'git',
                            'url': 'https://github.com/LCAS/lidar_object_detection_release.git',
                            'version': 'master'},
 'lindimp': {'external_dependencies': set(['actionlib',
                                           'actionlib_msgs',
                                           'dynamic_reconfigure',
                                           'genmsg',
                                           'geometry_msgs',
                                           'message_generation',
                                           'message_runtime',
                                           'nav_msgs',
                                           'python-webpy',
                                           'roscpp',
                                           'rospy',
                                           'sensor_msgs',
                                           'std_msgs',
                                           'std_srvs',
                                           'topic_tools']),
             'internal_dependencies': set(['flir_pantilt_d46',
                                           'lindimp_logging',
                                           'lindimp_museum_content',
                                           'mongodb_log',
                                           'mongodb_media_server',
                                           'mongodb_store',
                                           'mongodb_store_msgs',
                                           'roam_task',
                                           'scitos_msgs',
                                           'strands_executive_msgs',
                                           'strands_gazing',
                                           'strands_navigation_msgs',
                                           'strands_webserver',
                                           'strands_webtools',
                                           'topological_logging_manager']),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lindimp__ubuntu_xenial_amd64/',
             'packages': {'describe_exhibit': {'authors': [],
                                               'deps': set(['actionlib',
                                                            'actionlib_msgs',
                                                            'message_generation',
                                                            'message_runtime',
                                                            'rospy',
                                                            'std_msgs',
                                                            'strands_executive_msgs']),
                                               'description': u'The describe_exhibit package',
                                               'license': 'MIT',
                                               'maintainers': ['fdelduchetto'],
                                               'name': 'describe_exhibit',
                                               'repository': 'lindimp',
                                               'status': 'source'},
                          'email_logger': {'authors': [],
                                           'deps': set(['rospy',
                                                        'std_msgs']),
                                           'description': u'The email_logger package',
                                           'license': 'MIT',
                                           'maintainers': ['fdelduchetto'],
                                           'name': 'email_logger',
                                           'repository': 'lindimp',
                                           'status': 'source'},
                          'face_detector': {'authors': [],
                                            'deps': set(['message_generation',
                                                         'rospy',
                                                         'std_msgs']),
                                            'description': u'The face_detector package',
                                            'license': 'TODO, TODO',
                                            'maintainers': ['robpin'],
                                            'name': 'face_detector',
                                            'repository': 'lindimp',
                                            'status': 'source'},
                          'goto_and_describe': {'authors': [],
                                                'deps': set(['actionlib',
                                                             'actionlib_msgs',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'rospy',
                                                             'std_msgs',
                                                             'strands_executive_msgs']),
                                                'description': u'The goto_and_describe package',
                                                'license': 'MIT',
                                                'maintainers': ['fdelduchetto'],
                                                'name': 'goto_and_describe',
                                                'repository': 'lindimp',
                                                'status': 'source'},
                          'guided_tour': {'authors': [],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'rospy',
                                                       'std_msgs',
                                                       'strands_executive_msgs']),
                                          'description': u'The guided_tour package',
                                          'license': 'MIT',
                                          'maintainers': ['fdelduchetto'],
                                          'name': 'guided_tour',
                                          'repository': 'lindimp',
                                          'status': 'source'},
                          'image_tracker': {'authors': [],
                                            'deps': set(['message_generation',
                                                         'rospy',
                                                         'std_msgs']),
                                            'description': u'The image_tracker package',
                                            'license': 'TODO, TODO',
                                            'maintainers': ['robpin'],
                                            'name': 'image_tracker',
                                            'repository': 'lindimp',
                                            'status': 'source'},
                          'lindimp_bringup': {'authors': [],
                                              'deps': set([]),
                                              'description': u'The lindimp_bringup package',
                                              'license': 'TODO',
                                              'maintainers': ['Marc Hanheide',
                                                              'Francesco Del Duchetto'],
                                              'name': 'lindimp_bringup',
                                              'repository': 'lindimp',
                                              'status': 'source'},
                          'lindimp_control_ui': {'authors': ['Marc Hanheide'],
                                                 'deps': set(['geometry_msgs',
                                                              'message_generation',
                                                              'mongodb_media_server',
                                                              'python-webpy',
                                                              'strands_executive_msgs',
                                                              'strands_webtools']),
                                                 'description': u'The lindimp_control_ui package',
                                                 'license': 'MIT',
                                                 'maintainers': ['Marc Hanheide'],
                                                 'name': 'lindimp_control_ui',
                                                 'repository': 'lindimp',
                                                 'status': 'source'},
                          'lindimp_fulfillments': {'authors': [],
                                                   'deps': set([]),
                                                   'description': u'The lindimp_fulfilments package',
                                                   'license': 'TODO',
                                                   'maintainers': ['marc',
                                                                   'Francesco Del Duchetto'],
                                                   'name': 'lindimp_fulfillments',
                                                   'repository': 'lindimp',
                                                   'status': 'source'},
                          'lindimp_infremen': {'authors': ['Tom Krajnik'],
                                               'deps': set(['dynamic_reconfigure',
                                                            'genmsg',
                                                            'geometry_msgs',
                                                            'lindimp_museum_content',
                                                            'message_generation',
                                                            'mongodb_store',
                                                            'mongodb_store_msgs',
                                                            'roam_task',
                                                            'roscpp',
                                                            'scitos_msgs',
                                                            'std_msgs',
                                                            'std_srvs',
                                                            'strands_executive_msgs',
                                                            'strands_navigation_msgs']),
                                               'description': u'.',
                                               'license': 'MIT',
                                               'maintainers': ['Marc Hanheide'],
                                               'name': 'lindimp_infremen',
                                               'repository': 'lindimp',
                                               'status': 'source'},
                          'lindimp_logging': {'authors': [],
                                              'deps': set(['actionlib',
                                                           'actionlib_msgs',
                                                           'message_generation',
                                                           'mongodb_log',
                                                           'std_msgs',
                                                           'topic_tools',
                                                           'topological_logging_manager']),
                                              'description': u'The lindimp_logging package',
                                              'license': 'MIT',
                                              'maintainers': ['cdondrup'],
                                              'name': 'lindimp_logging',
                                              'repository': 'lindimp',
                                              'status': 'source'},
                          'lindimp_museum_content': {'authors': [],
                                                     'deps': set(['message_generation',
                                                                  'message_runtime']),
                                                     'description': u'The lindimp_museum_content package',
                                                     'license': 'TODO',
                                                     'maintainers': ['Francesco Del Duchetto'],
                                                     'name': 'lindimp_museum_content',
                                                     'repository': 'lindimp',
                                                     'status': 'source'},
                          'lindimp_navigation': {'authors': [],
                                                 'deps': set([]),
                                                 'description': u'The lindimp_navigation package',
                                                 'license': 'TODO',
                                                 'maintainers': ['Francesco Del Duchetto'],
                                                 'name': 'lindimp_navigation',
                                                 'repository': 'lindimp',
                                                 'status': 'source'},
                          'lindimp_roam_bringup': {'authors': [],
                                                   'deps': set(['lindimp_infremen',
                                                                'roam_task']),
                                                   'description': u'The lindimp_roam_bringup package',
                                                   'license': 'MIT',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'lindimp_roam_bringup',
                                                   'repository': 'lindimp',
                                                   'status': 'source'},
                          'lindimp_stt': {'authors': [],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'message_generation']),
                                          'description': u'The speech-to-text package',
                                          'license': 'TODO',
                                          'maintainers': ['Francesco Del Duchetto'],
                                          'name': 'lindimp_stt',
                                          'repository': 'lindimp',
                                          'status': 'source'},
                          'lindimp_ui': {'authors': [],
                                         'deps': set([]),
                                         'description': u'The lindimp_ui package',
                                         'license': 'TODO',
                                         'maintainers': ['robpin',
                                                         'Francesco Del Duchetto'],
                                         'name': 'lindimp_ui',
                                         'repository': 'lindimp',
                                         'status': 'source'},
                          'people_identification': {'authors': [],
                                                    'deps': set(['rospy',
                                                                 'std_msgs']),
                                                    'description': u'The people_identification package',
                                                    'license': 'TODO, TODO',
                                                    'maintainers': ['robpin'],
                                                    'name': 'people_identification',
                                                    'repository': 'lindimp',
                                                    'status': 'source'},
                          'roam_task': {'authors': [],
                                        'deps': set(['actionlib',
                                                     'actionlib_msgs',
                                                     'flir_pantilt_d46',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'rospy',
                                                     'sensor_msgs',
                                                     'std_msgs',
                                                     'strands_executive_msgs',
                                                     'strands_gazing',
                                                     'strands_webserver']),
                                        'description': u'The roam_task package',
                                        'license': 'MIT',
                                        'maintainers': ['Marc Hanheide'],
                                        'name': 'roam_task',
                                        'repository': 'lindimp',
                                        'status': 'source'},
                          'robust_charging': {'authors': [],
                                              'deps': set(['actionlib',
                                                           'actionlib_msgs',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'rospy',
                                                           'std_msgs',
                                                           'strands_executive_msgs']),
                                              'description': u'The robust_charging package',
                                              'license': 'MIT',
                                              'maintainers': ['fdelduchetto'],
                                              'name': 'robust_charging',
                                              'repository': 'lindimp',
                                              'status': 'source'},
                          'scitos_virtual_bumper': {'authors': ['gestom'],
                                                    'deps': set(['geometry_msgs',
                                                                 'message_generation',
                                                                 'message_runtime',
                                                                 'nav_msgs',
                                                                 'roscpp',
                                                                 'rospy',
                                                                 'scitos_msgs',
                                                                 'std_msgs']),
                                                    'description': u'Puts robot on free run whenever pushed',
                                                    'license': 'WTFPL',
                                                    'maintainers': ['gestom'],
                                                    'name': 'scitos_virtual_bumper',
                                                    'repository': 'lindimp',
                                                    'status': 'source'},
                          'tasks_utils': {'authors': ['fdelduchetto'],
                                          'deps': set(['rospy']),
                                          'description': u'A package for lindimp tasks utilities.',
                                          'license': 'MIT',
                                          'maintainers': ['fdelduchetto'],
                                          'name': 'tasks_utils',
                                          'repository': 'lindimp',
                                          'status': 'source'},
                          'tour_guide_activation': {'authors': [],
                                                    'deps': set(['actionlib',
                                                                 'actionlib_msgs',
                                                                 'lindimp_logging',
                                                                 'message_generation',
                                                                 'message_runtime',
                                                                 'rospy',
                                                                 'std_msgs',
                                                                 'strands_executive_msgs']),
                                                    'description': u'The tour_guide_activation package',
                                                    'license': 'MIT',
                                                    'maintainers': ['fdelduchetto'],
                                                    'name': 'tour_guide_activation',
                                                    'repository': 'lindimp',
                                                    'status': 'source'}},
             'required_by_repositories': set(['people_detection']),
             'requires_repositories': set(['mongodb_store',
                                           'scitos_common',
                                           'scitos_drivers',
                                           'strands_executive',
                                           'strands_hri',
                                           'strands_navigation',
                                           'strands_ui',
                                           'strands_webtools']),
             'status': 'source',
             'type': 'git',
             'url': 'https://github.com/LCAS/LindIMP.git',
             'version': 'master'},
 'mapping_msgs': {'external_dependencies': set(['actionlib',
                                                'actionlib_msgs',
                                                'message_generation',
                                                'roscpp',
                                                'shape_msgs',
                                                'std_msgs']),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mapping_msgs__ubuntu_xenial_amd64/',
                  'packages': {'mapping_msgs': {'authors': [],
                                                'deps': set(['actionlib',
                                                             'actionlib_msgs',
                                                             'message_generation',
                                                             'roscpp',
                                                             'shape_msgs',
                                                             'std_msgs']),
                                                'description': u'The ILIAD mapping_msgs package',
                                                'license': 'TODO',
                                                'maintainers': ['Martin Magnusson'],
                                                'name': 'mapping_msgs',
                                                'repository': 'mapping_msgs',
                                                'status': 'source'}},
                  'required_by_repositories': set([]),
                  'requires_repositories': set([]),
                  'status': 'source',
                  'type': 'git',
                  'url': 'https://gitsvn-nt.oru.se/iliad/software/mapping_msgs.git',
                  'version': 'master'},
 'marvelmind_nav_lcas': {'external_dependencies': set(['catkin',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'roscpp',
                                                       'rospy',
                                                       'std_msgs',
                                                       'visualization_msgs']),
                         'internal_dependencies': set([]),
                         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__marvelmind_nav_lcas__ubuntu_xenial_amd64/',
                         'packages': {'marvelmind_nav': {'authors': ['smoker77'],
                                                         'deps': set(['catkin',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'roscpp',
                                                                      'rospy',
                                                                      'std_msgs',
                                                                      'visualization_msgs']),
                                                         'description': 'Marvelmind local navigation system',
                                                         'license': 'BSD',
                                                         'maintainers': ['Marc Hanheide'],
                                                         'name': 'marvelmind_nav',
                                                         'repository': 'marvelmind_nav_lcas',
                                                         'status': 'released'}},
                         'required_by_repositories': set(['rasberry']),
                         'requires_repositories': set([]),
                         'status': 'released',
                         'type': 'git',
                         'url': 'https://github.com/LCAS/ros_marvelmind_package.git',
                         'version': 'master'},
 'mod_ros': {'external_dependencies': set(['catkin',
                                           'geometry_msgs',
                                           'message_generation',
                                           'message_runtime',
                                           'roscpp',
                                           'rospy',
                                           'rviz',
                                           'std_msgs',
                                           'tf']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mod_ros__ubuntu_xenial_amd64/',
             'packages': {'cliffmap_ros': {'authors': '',
                                           'deps': set(['catkin',
                                                        'geometry_msgs',
                                                        'message_generation',
                                                        'message_runtime',
                                                        'roscpp',
                                                        'std_msgs',
                                                        'tf']),
                                           'description': 'The cliffmap_ros package',
                                           'license': 'LGPLv3',
                                           'maintainers': ['Chittaranjan Srinivas Swaminathan'],
                                           'name': 'cliffmap_ros',
                                           'repository': 'mod_ros',
                                           'status': 'released'},
                          'cliffmap_rviz_plugin': {'authors': '',
                                                   'deps': set(['catkin',
                                                                'cliffmap_ros',
                                                                'roscpp',
                                                                'rviz']),
                                                   'description': 'Provides an RViz plugin for cliffmaps',
                                                   'license': 'LGPLv3',
                                                   'maintainers': ['Chittaranjan Srinivas Swaminathan'],
                                                   'name': 'cliffmap_rviz_plugin',
                                                   'repository': 'mod_ros',
                                                   'status': 'released'},
                          'gmmtmap_ros': {'authors': '',
                                          'deps': set(['catkin',
                                                       'geometry_msgs',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'roscpp',
                                                       'std_msgs',
                                                       'tf']),
                                          'description': 'Implementation of GMMT-maps and ros interfaces',
                                          'license': 'LGPLv3',
                                          'maintainers': ['Chittaranjan Swaminathan'],
                                          'name': 'gmmtmap_ros',
                                          'repository': 'mod_ros',
                                          'status': 'released'},
                          'gmmtmap_rviz_plugin': {'authors': '',
                                                  'deps': set(['catkin',
                                                               'gmmtmap_ros',
                                                               'roscpp',
                                                               'rviz']),
                                                  'description': 'Provides an RViz plugin for GMMT-maps',
                                                  'license': 'LGPLv3',
                                                  'maintainers': ['Chittaranjan Srinivas Swaminathan'],
                                                  'name': 'gmmtmap_rviz_plugin',
                                                  'repository': 'mod_ros',
                                                  'status': 'released'},
                          'pedsim_scenarios': {'authors': '',
                                               'deps': set(['catkin']),
                                               'description': 'Some simulation scenarios for pedsim',
                                               'license': 'LGPLv3',
                                               'maintainers': ['Chittaranjan Swaminathan'],
                                               'name': 'pedsim_scenarios',
                                               'repository': 'mod_ros',
                                               'status': 'released'},
                          'stefmap_ros': {'authors': '',
                                          'deps': set(['catkin',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'roscpp',
                                                       'rospy',
                                                       'std_msgs']),
                                          'description': 'The stefmap_ros package',
                                          'license': 'TODO',
                                          'maintainers': ['sergi'],
                                          'name': 'stefmap_ros',
                                          'repository': 'mod_ros',
                                          'status': 'released'},
                          'stefmap_rviz_plugin': {'authors': '',
                                                  'deps': set(['catkin',
                                                               'roscpp',
                                                               'rviz',
                                                               'stefmap_ros']),
                                                  'description': 'Provides an RViz plugin for stefmaps',
                                                  'license': 'LGPLv3',
                                                  'maintainers': ['Chittaranjan Srinivas Swaminathan'],
                                                  'name': 'stefmap_rviz_plugin',
                                                  'repository': 'mod_ros',
                                                  'status': 'released'}},
             'required_by_repositories': set(['iliad_smp', 'ompl_planners']),
             'requires_repositories': set([]),
             'status': 'released',
             'type': 'git',
             'url': 'https://github.com/ksatyaki/mod_ros.git',
             'version': 'master'},
 'mongodb_store': {'external_dependencies': set(['actionlib',
                                                 'actionlib_msgs',
                                                 'catkin',
                                                 'geometry_msgs',
                                                 'message_generation',
                                                 'message_runtime',
                                                 'roscpp',
                                                 'rosgraph',
                                                 'roslib',
                                                 'rospy',
                                                 'rostest',
                                                 'rostopic',
                                                 'sensor_msgs',
                                                 'std_msgs',
                                                 'std_srvs',
                                                 'tf',
                                                 'topic_tools']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mongodb_store__ubuntu_xenial_amd64/',
                   'packages': {'libmongocxx_ros': {'authors': '',
                                                    'deps': set(['catkin',
                                                                 'roscpp']),
                                                    'description': 'A wrapper for the libmongocxx for mongodb_store',
                                                    'license': 'Apache',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'libmongocxx_ros',
                                                    'repository': 'mongodb_store',
                                                    'status': 'released'},
                                'mongodb_log': {'authors': ['Tim Niemueller'],
                                                'deps': set(['catkin',
                                                             'libmongocxx_ros',
                                                             'mongodb_store',
                                                             'rosgraph',
                                                             'roslib',
                                                             'rospy',
                                                             'rostopic',
                                                             'sensor_msgs',
                                                             'tf']),
                                                'description': 'The mongodb_log package',
                                                'license': 'GPLv2',
                                                'maintainers': ['Marc Hanheide'],
                                                'name': 'mongodb_log',
                                                'repository': 'mongodb_store',
                                                'status': 'released'},
                                'mongodb_store': {'authors': ['Chris Burbridge',
                                                              'Nick Hawes'],
                                                  'deps': set(['catkin',
                                                               'geometry_msgs',
                                                               'libmongocxx_ros',
                                                               'message_generation',
                                                               'mongodb_store_msgs',
                                                               'roscpp',
                                                               'rospy',
                                                               'rostest',
                                                               'std_msgs',
                                                               'std_srvs',
                                                               'topic_tools']),
                                                  'description': 'A package to support MongoDB-based storage and analysis for data from a ROS system, eg. saved messages, configurations etc',
                                                  'license': 'MIT',
                                                  'maintainers': ['Nick Hawes'],
                                                  'name': 'mongodb_store',
                                                  'repository': 'mongodb_store',
                                                  'status': 'released'},
                                'mongodb_store_msgs': {'authors': ['Nick Hawes'],
                                                       'deps': set(['actionlib',
                                                                    'actionlib_msgs',
                                                                    'catkin',
                                                                    'message_generation',
                                                                    'message_runtime']),
                                                       'description': 'The mongodb_store_msgs package',
                                                       'license': 'MIT',
                                                       'maintainers': ['Nick Hawes'],
                                                       'name': 'mongodb_store_msgs',
                                                       'repository': 'mongodb_store',
                                                       'status': 'released'}},
                   'required_by_repositories': set(['fremen',
                                                    'lindimp',
                                                    'rasberry',
                                                    'robomongo_ros',
                                                    'scitos_apps',
                                                    'strands_apps',
                                                    'strands_executive',
                                                    'strands_executive_behaviours',
                                                    'strands_hri',
                                                    'strands_movebase',
                                                    'strands_navigation',
                                                    'strands_perception_people',
                                                    'strands_ui']),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/strands-project/mongodb_store.git',
                   'version': 'kinetic-devel'},
 'ncnr_uol': {'external_dependencies': set(['actionlib',
                                            'actionlib_msgs',
                                            'clang',
                                            'cmake',
                                            'czmq',
                                            'glut',
                                            'libedit-dev',
                                            'libncurses-dev',
                                            'libreadline',
                                            'libxmu-dev',
                                            'message_generation',
                                            'octomap_server',
                                            'rospy',
                                            'std_msgs',
                                            'topic_tools',
                                            'xterm']),
              'internal_dependencies': set(['kinect2_description',
                                            'libfranka',
                                            'ms_octomap_server',
                                            'ncnr_navigation',
                                            'rasberry_gazebo',
                                            'thorvald_bringup',
                                            'thorvald_teleop',
                                            'thorvald_twist_mux',
                                            'tradr_path_planner',
                                            'tradr_trajectory_control',
                                            'velodyne_description8',
                                            'velodyne_gazebo_plugins8']),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ncnr_uol__ubuntu_xenial_amd64/',
              'packages': {'ncnr_description': {'authors': ['Marc Hanheide',
                                                            'Riccardo Polvara'],
                                                'deps': set(['rasberry_gazebo',
                                                             'rospy',
                                                             'velodyne_description8',
                                                             'velodyne_gazebo_plugins8']),
                                                'description': u'The ncnr_description package',
                                                'license': 'MIT',
                                                'maintainers': ['Marc Hanheide',
                                                                'Riccardo Polvara'],
                                                'name': 'ncnr_description',
                                                'repository': 'ncnr_uol',
                                                'status': 'source'},
                           'ncnr_gazebo': {'authors': ['Marc Hanheide',
                                                       'Riccardo Polvara'],
                                           'deps': set(['kinect2_description',
                                                        'ncnr_navigation',
                                                        'rasberry_gazebo',
                                                        'rospy',
                                                        'thorvald_bringup',
                                                        'thorvald_teleop',
                                                        'thorvald_twist_mux',
                                                        'velodyne_description8']),
                                           'description': u'The ncnr_gazebo package',
                                           'license': 'MIT',
                                           'maintainers': ['Marc Hanheide',
                                                           'Riccardo Polvara'],
                                           'name': 'ncnr_gazebo',
                                           'repository': 'ncnr_uol',
                                           'status': 'source'},
                           'ncnr_logging': {'authors': [],
                                            'deps': set(['actionlib',
                                                         'actionlib_msgs',
                                                         'message_generation',
                                                         'std_msgs',
                                                         'topic_tools']),
                                            'description': u'The ncnr_logging package',
                                            'license': 'MIT',
                                            'maintainers': ['Riccardo Polvara'],
                                            'name': 'ncnr_logging',
                                            'repository': 'ncnr_uol',
                                            'status': 'source'},
                           'ncnr_navigation': {'authors': ['Marc Hanheide',
                                                           'Riccardo Polvara'],
                                               'deps': set(['ms_octomap_server',
                                                            'octomap_server',
                                                            'rasberry_gazebo',
                                                            'rospy',
                                                            'thorvald_bringup',
                                                            'tradr_path_planner',
                                                            'tradr_trajectory_control']),
                                               'description': u'The ncnr_navigation package',
                                               'license': 'MIT',
                                               'maintainers': ['Marc Hanheide',
                                                               'Riccardo Polvara'],
                                               'name': 'ncnr_navigation',
                                               'repository': 'ncnr_uol',
                                               'status': 'source'},
                           'sl_lcas': {'authors': [],
                                       'deps': set(['clang',
                                                    'cmake',
                                                    'czmq',
                                                    'glut',
                                                    'libedit-dev',
                                                    'libfranka',
                                                    'libncurses-dev',
                                                    'libreadline',
                                                    'libxmu-dev',
                                                    'xterm']),
                                       'description': u'The sl_lcas package',
                                       'license': 'TODO',
                                       'maintainers': ['Marc Hanheide'],
                                       'name': 'sl_lcas',
                                       'repository': 'ncnr_uol',
                                       'status': 'source'}},
              'required_by_repositories': set([]),
              'requires_repositories': set(['depth_sensors',
                                            'libfranka_lcas',
                                            'rasberry',
                                            'thorvald',
                                            'tradr_uol',
                                            'velodyne_simulator8']),
              'status': 'source',
              'type': 'git',
              'url': 'https://github.com/LCAS/ncnr.git',
              'version': 'master'},
 'ndt_core': {'external_dependencies': set(['angles',
                                            'catkin',
                                            'cmake_modules',
                                            'cv_bridge',
                                            'eigen_conversions',
                                            'laser_geometry',
                                            'message_generation',
                                            'message_runtime',
                                            'nav_msgs',
                                            'pcl_conversions',
                                            'pcl_ros',
                                            'roscpp',
                                            'rviz',
                                            'sensor_msgs',
                                            'std_msgs',
                                            'tf',
                                            'tf_conversions',
                                            'velodyne_msgs']),
              'internal_dependencies': set(['ndt_generic',
                                            'ndt_map',
                                            'velodyne_pointcloud_oru']),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_core__ubuntu_xenial_amd64/',
              'packages': {'ndt_core': {'authors': ['Henrik Andreasson',
                                                    'Todor Stoyanov',
                                                    'Jari Saarinen',
                                                    'Tomasz Kucner'],
                                        'deps': set(['catkin',
                                                     'ndt_generic',
                                                     'ndt_map',
                                                     'ndt_registration',
                                                     'ndt_rviz',
                                                     'ndt_visualisation']),
                                        'description': 'The ndt_core package',
                                        'license': 'CC BY-SA 4.0',
                                        'maintainers': ['Tomasz Kucner',
                                                        'Henrik Andreasson',
                                                        'Todor Stoyanov',
                                                        'Martin Magnusson'],
                                        'name': 'ndt_core',
                                        'repository': 'ndt_core',
                                        'status': 'released'},
                           'ndt_generic': {'authors': ['Henrik Andreasson'],
                                           'deps': set(['angles',
                                                        'catkin',
                                                        'cmake_modules',
                                                        'laser_geometry',
                                                        'sensor_msgs',
                                                        'tf_conversions',
                                                        'velodyne_msgs',
                                                        'velodyne_pointcloud_oru']),
                                           'description': 'The ndt_generic package',
                                           'license': 'CC BY-SA 4.0',
                                           'maintainers': ['Henrik Andreasson',
                                                           'Todor Stoyanov'],
                                           'name': 'ndt_generic',
                                           'repository': 'ndt_core',
                                           'status': 'released'},
                           'ndt_map': {'authors': ['Todor Stoyanov',
                                                   'Jari Saarinen',
                                                   'Henrik Andreasson'],
                                       'deps': set(['catkin',
                                                    'cmake_modules',
                                                    'cv_bridge',
                                                    'message_generation',
                                                    'message_runtime',
                                                    'nav_msgs',
                                                    'pcl_conversions',
                                                    'pcl_ros',
                                                    'roscpp',
                                                    'std_msgs',
                                                    'velodyne_pointcloud_oru']),
                                       'description': 'Contains the definitions of the 3D Normal Distributions Transform data structures, used for mapping, registration, etc.',
                                       'license': 'CC BY-SA 4.0',
                                       'maintainers': ['Todor Stoyanov',
                                                       'Henrik Andreasson',
                                                       'Martin Magnusson',
                                                       'Tomasz Kucner'],
                                       'name': 'ndt_map',
                                       'repository': 'ndt_core',
                                       'status': 'released'},
                           'ndt_registration': {'authors': ['Todor Stoyanov',
                                                            'Jari Saarinen',
                                                            'Henrik Andreasson'],
                                                'deps': set(['catkin',
                                                             'cmake_modules',
                                                             'ndt_generic',
                                                             'ndt_map',
                                                             'pcl_ros',
                                                             'tf',
                                                             'tf_conversions',
                                                             'velodyne_pointcloud_oru']),
                                                'description': 'Contains a new implementation of 3D NDT registration. Used to find the relative positions of two point clouds.',
                                                'license': 'CC BY-SA 4.0',
                                                'maintainers': ['Todor Stoyanov',
                                                                'Henrik Andreasson',
                                                                'Martin Magnusson'],
                                                'name': 'ndt_registration',
                                                'repository': 'ndt_core',
                                                'status': 'released'},
                           'ndt_rviz': {'authors': ['Tomasz Kucner'],
                                        'deps': set(['catkin',
                                                     'cmake_modules',
                                                     'eigen_conversions',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'ndt_map',
                                                     'rviz',
                                                     'tf_conversions']),
                                        'description': 'The ndt_rviz package',
                                        'license': 'CC BY-SA 4.0',
                                        'maintainers': ['Tomasz Kucner',
                                                        'Todor Stoyanov'],
                                        'name': 'ndt_rviz',
                                        'repository': 'ndt_core',
                                        'status': 'released'},
                           'ndt_visualisation': {'authors': ['Henrik Andreasson',
                                                             'Todor Stoyanov'],
                                                 'deps': set(['catkin',
                                                              'cmake_modules',
                                                              'message_runtime',
                                                              'ndt_map',
                                                              'pcl_ros']),
                                                 'description': 'Contains classes for creating an ndt visualization window. Initial implementation on top of mrpt.',
                                                 'license': 'CC BY-SA 4.0',
                                                 'maintainers': ['Henrik Andreasson',
                                                                 'Todor Stoyanov'],
                                                 'name': 'ndt_visualisation',
                                                 'repository': 'ndt_core',
                                                 'status': 'released'}},
              'required_by_repositories': set(['graph_map', 'ndt_tools']),
              'requires_repositories': set(['velodyne_oru']),
              'status': 'released',
              'type': 'git',
              'url': 'https://gitsvn-nt.oru.se/software/ndt_core.git',
              'version': 'master'},
 'ndt_tools': {'external_dependencies': set(['catkin',
                                             'eigen_conversions',
                                             'genmsg',
                                             'geometry_msgs',
                                             'laser_geometry',
                                             'message_filters',
                                             'message_runtime',
                                             'pcl_ros',
                                             'rosconsole',
                                             'roscpp',
                                             'rviz',
                                             'sensor_msgs',
                                             'std_srvs',
                                             'tf',
                                             'tf_conversions',
                                             'velodyne_msgs',
                                             'velodyne_pointcloud',
                                             'visualization_msgs']),
               'internal_dependencies': set(['ndt_fuser',
                                             'ndt_generic',
                                             'ndt_localization',
                                             'ndt_map',
                                             'ndt_registration',
                                             'ndt_rviz',
                                             'ndt_visualisation',
                                             'velodyne_pointcloud_oru']),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_tools__ubuntu_xenial_amd64/',
               'packages': {'ndt_feature_finder': {'authors': ['MalcolmMielle'],
                                                   'deps': set(['catkin',
                                                                'ndt_fuser',
                                                                'ndt_map',
                                                                'rviz']),
                                                   'description': 'The ndt_feature_finder package',
                                                   'license': 'CC BY-SA 4.0',
                                                   'maintainers': ['MalcolmMielle'],
                                                   'name': 'ndt_feature_finder',
                                                   'repository': 'ndt_tools',
                                                   'status': 'released'},
                            'ndt_fuser': {'authors': ['Todor Stoyanov',
                                                      'Jari Saarinen',
                                                      'Henrik Andreasson'],
                                          'deps': set(['catkin',
                                                       'laser_geometry',
                                                       'message_runtime',
                                                       'ndt_generic',
                                                       'ndt_map',
                                                       'ndt_registration',
                                                       'ndt_visualisation',
                                                       'rosconsole',
                                                       'sensor_msgs',
                                                       'std_srvs',
                                                       'visualization_msgs']),
                                          'description': 'ndt_fuser',
                                          'license': 'CC BY-SA 4.0',
                                          'maintainers': ['Todor Stoyanov',
                                                          'Henrik Andreasson',
                                                          'Tomasz Kucner',
                                                          'Malcolm Mielle',
                                                          'Daniel Adolfsson'],
                                          'name': 'ndt_fuser',
                                          'repository': 'ndt_tools',
                                          'status': 'released'},
                            'ndt_localization': {'authors': ['Tomasz Kucner'],
                                                 'deps': set(['catkin',
                                                              'geometry_msgs',
                                                              'laser_geometry',
                                                              'message_filters',
                                                              'ndt_map',
                                                              'roscpp',
                                                              'sensor_msgs',
                                                              'tf_conversions',
                                                              'velodyne_pointcloud_oru']),
                                                 'description': 'The ndt_localization package',
                                                 'license': 'CC BY-SA 4.0',
                                                 'maintainers': ['Tomasz Kucner',
                                                                 'Todor Stoyanov'],
                                                 'name': 'ndt_localization',
                                                 'repository': 'ndt_tools',
                                                 'status': 'released'},
                            'ndt_offline': {'authors': ['Henrik Andreasson'],
                                            'deps': set(['catkin',
                                                         'eigen_conversions',
                                                         'genmsg',
                                                         'ndt_fuser',
                                                         'ndt_generic',
                                                         'ndt_localization',
                                                         'ndt_map',
                                                         'ndt_registration',
                                                         'ndt_rviz',
                                                         'ndt_visualisation',
                                                         'pcl_ros',
                                                         'tf',
                                                         'tf_conversions',
                                                         'velodyne_msgs',
                                                         'velodyne_pointcloud']),
                                            'description': 'The ndt_offline package',
                                            'license': 'CC BY-SA 4.0',
                                            'maintainers': ['Henrik Andreasson',
                                                            'Todor Stoyanov'],
                                            'name': 'ndt_offline',
                                            'repository': 'ndt_tools',
                                            'status': 'released'},
                            'ndt_tools': {'authors': ['Henrik Andreasson',
                                                      'Todor Stoyanov',
                                                      'Jari Saarinen',
                                                      'Tomasz Kucner'],
                                          'deps': set(['catkin',
                                                       'ndt_feature_finder',
                                                       'ndt_fuser',
                                                       'ndt_localization',
                                                       'ndt_offline']),
                                          'description': 'The ndt_tools package',
                                          'license': 'CC BY-SA 4.0',
                                          'maintainers': ['Tomasz Kucner',
                                                          'Henrik Andreasson',
                                                          'Todor Stoyanov',
                                                          'Martin Magnusson'],
                                          'name': 'ndt_tools',
                                          'repository': 'ndt_tools',
                                          'status': 'released'}},
               'required_by_repositories': set(['graph_map']),
               'requires_repositories': set(['ndt_core', 'velodyne_oru']),
               'status': 'released',
               'type': 'git',
               'url': 'https://gitsvn-nt.oru.se/software/ndt_tools.git',
               'version': 'master'},
 'ompl_planners': {'external_dependencies': set(['catkin',
                                                 'costmap_2d',
                                                 'mrpt1',
                                                 'nav_msgs',
                                                 'ompl',
                                                 'roscpp',
                                                 'visualization_msgs']),
                   'internal_dependencies': set(['cliffmap_ros',
                                                 'gmmtmap_ros',
                                                 'ompl_mod_objectives',
                                                 'stefmap_ros']),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ompl_planners__ubuntu_xenial_amd64/',
                   'packages': {'ompl_mod_objectives': {'authors': ['Chittaranjan Swaminathan'],
                                                        'deps': set(['catkin',
                                                                     'cliffmap_ros',
                                                                     'gmmtmap_ros',
                                                                     'ompl',
                                                                     'roscpp',
                                                                     'stefmap_ros']),
                                                        'description': 'This package defines optimization objectives for planning over Maps of Dynamics',
                                                        'license': 'LGPLv3',
                                                        'maintainers': ['Chittaranjan Swaminathan'],
                                                        'name': 'ompl_mod_objectives',
                                                        'repository': 'ompl_planners',
                                                        'status': 'released'},
                                'ompl_planners_ros': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'cliffmap_ros',
                                                                   'costmap_2d',
                                                                   'mrpt1',
                                                                   'nav_msgs',
                                                                   'ompl',
                                                                   'ompl_mod_objectives',
                                                                   'roscpp',
                                                                   'visualization_msgs']),
                                                      'description': 'The ompl_planners_ros package',
                                                      'license': 'LGPLv3',
                                                      'maintainers': ['Chittaranjan Srinivas Swaminathan'],
                                                      'name': 'ompl_planners_ros',
                                                      'repository': 'ompl_planners',
                                                      'status': 'released'}},
                   'required_by_repositories': set(['iliad_smp']),
                   'requires_repositories': set(['mod_ros']),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/ksatyaki/ompl_planners.git',
                   'version': 'master'},
 'openni_wrapper': {'external_dependencies': set(['catkin',
                                                  'class_loader',
                                                  'cv_bridge',
                                                  'depth_image_proc',
                                                  'image_proc',
                                                  'nodelet',
                                                  'roscpp',
                                                  'rospy',
                                                  'std_msgs']),
                    'internal_dependencies': set([]),
                    'jenkins_job': None,
                    'packages': {'openni_wrapper': {'authors': '',
                                                    'deps': set(['catkin',
                                                                 'class_loader',
                                                                 'cv_bridge',
                                                                 'depth_image_proc',
                                                                 'image_proc',
                                                                 'nodelet',
                                                                 'roscpp',
                                                                 'rospy',
                                                                 'std_msgs']),
                                                    'description': 'The openniWrapper package',
                                                    'license': 'Apache License Version 2.0',
                                                    'maintainers': ['Rares Ambrus'],
                                                    'name': 'openni_wrapper',
                                                    'repository': 'openni_wrapper',
                                                    'status': 'released'}},
                    'required_by_repositories': set(['strands_morse']),
                    'requires_repositories': set([]),
                    'status': 'released',
                    'type': 'git',
                    'url': None,
                    'version': 'master'},
 'optis_drivers': {'external_dependencies': set(['camera_info_manager',
                                                 'catkin',
                                                 'dynamic_reconfigure',
                                                 'image_transport',
                                                 'message_generation',
                                                 'message_runtime',
                                                 'roscpp',
                                                 'sensor_msgs',
                                                 'std_msgs',
                                                 'std_srvs']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__optis_drivers__ubuntu_xenial_amd64/',
                   'packages': {'optris_drivers': {'authors': ['Stefan May (Nuremberg Institute of Technology Georg Simon Ohm - www.th-nuernberg.de)',
                                                               '64-Bit platform supported by Fraunhofer IPA (www.ipa.fraunhofer.de)',
                                                               u'Support for ROS hydro migration by Christopher-Eyk Hrabia (DAI-Labor, Technische Universit\xe4t Berlin)'],
                                                   'deps': set(['camera_info_manager',
                                                                'catkin',
                                                                'dynamic_reconfigure',
                                                                'image_transport',
                                                                'message_generation',
                                                                'message_runtime',
                                                                'roscpp',
                                                                'sensor_msgs',
                                                                'std_msgs',
                                                                'std_srvs']),
                                                   'description': 'ROS nodes wrapping the binary driver for Optris thermal imager devices.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'optris_drivers',
                                                   'repository': 'optis_drivers',
                                                   'status': 'released'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/optris_drivers.git',
                   'version': 'kinetic-devel'},
 'oru_navigation': {'external_dependencies': set(['angles',
                                                  'catkin',
                                                  'cmake_modules',
                                                  'create_description',
                                                  'cv_bridge',
                                                  'eigen_conversions',
                                                  'geometry_msgs',
                                                  'kobuki_description',
                                                  'laser_geometry',
                                                  'map_server',
                                                  'message_generation',
                                                  'message_runtime',
                                                  'nav_msgs',
                                                  'pcl_conversions',
                                                  'pcl_ros',
                                                  'resource_retriever',
                                                  'rosbag',
                                                  'rosconsole',
                                                  'roscpp',
                                                  'rospy',
                                                  'sensor_msgs',
                                                  'std_msgs',
                                                  'std_srvs',
                                                  'tf',
                                                  'tf_conversions',
                                                  'urdf',
                                                  'visualization_msgs',
                                                  'xacro']),
                    'internal_dependencies': set(['acado',
                                                  'asus_description',
                                                  'kinect2_description',
                                                  'orunav_constraint_extract',
                                                  'orunav_conversions',
                                                  'orunav_generic',
                                                  'orunav_geometry',
                                                  'orunav_msgs',
                                                  'orunav_rviz',
                                                  'orunav_trajectory_processor',
                                                  'velodyne_description8']),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__oru_navigation__ubuntu_xenial_amd64/',
                    'packages': {'cititruck_description': {'authors': '',
                                                           'deps': set(['asus_description',
                                                                        'catkin',
                                                                        'create_description',
                                                                        'kinect2_description',
                                                                        'kobuki_description',
                                                                        'urdf',
                                                                        'velodyne_description8',
                                                                        'xacro']),
                                                           'description': 'The cititruck_description package',
                                                           'license': 'TODO',
                                                           'maintainers': ['Henrik Andreasson'],
                                                           'name': 'cititruck_description',
                                                           'repository': 'oru_navigation',
                                                           'status': 'released'},
                                 'cititruck_gazebo': {'authors': '',
                                                      'deps': set(['catkin']),
                                                      'description': 'The cititruck_gazebo package',
                                                      'license': 'TODO',
                                                      'maintainers': ['Henrik Andreasson'],
                                                      'name': 'cititruck_gazebo',
                                                      'repository': 'oru_navigation',
                                                      'status': 'released'},
                                 'cititruck_teleop': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'roscpp',
                                                                   'tf']),
                                                      'description': 'The cititruck_teleop package',
                                                      'license': 'TODO',
                                                      'maintainers': ['Henrik Andreasson'],
                                                      'name': 'cititruck_teleop',
                                                      'repository': 'oru_navigation',
                                                      'status': 'released'},
                                 'euro_pallet': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'resource_retriever',
                                                              'roscpp',
                                                              'visualization_msgs']),
                                                 'description': 'The euro_pallet package',
                                                 'license': 'TODO',
                                                 'maintainers': ['Henrik Andreasson'],
                                                 'name': 'euro_pallet',
                                                 'repository': 'oru_navigation',
                                                 'status': 'released'},
                                 'gazebo_models_oru': {'authors': '',
                                                       'deps': set(['catkin']),
                                                       'description': 'gazebo_models_oru',
                                                       'license': 'TODO',
                                                       'maintainers': ['Henrik Andreasson'],
                                                       'name': 'gazebo_models_oru',
                                                       'repository': 'oru_navigation',
                                                       'status': 'released'},
                                 'gazebo_plugins_oru': {'authors': '',
                                                        'deps': set(['catkin',
                                                                     'cmake_modules',
                                                                     'orunav_generic',
                                                                     'roscpp',
                                                                     'rospy']),
                                                        'description': 'The gazebo_plugins_oru package',
                                                        'license': 'TODO',
                                                        'maintainers': ['Henrik Andreasson'],
                                                        'name': 'gazebo_plugins_oru',
                                                        'repository': 'oru_navigation',
                                                        'status': 'released'},
                                 'gazebo_worlds_oru': {'authors': '',
                                                       'deps': set(['catkin']),
                                                       'description': 'The gazebo_worlds_oru package',
                                                       'license': 'TODO',
                                                       'maintainers': ['Henrik Andreasson'],
                                                       'name': 'gazebo_worlds_oru',
                                                       'repository': 'oru_navigation',
                                                       'status': 'released'},
                                 'navigation_oru': {'authors': ['Henrik Andreasson',
                                                                'Federico Pecora',
                                                                'Todor Stoyanov',
                                                                'Marcello Cirillo',
                                                                'Daniel Canelhas',
                                                                'Alexander Sherikov',
                                                                'Dimitar Dimitrov'],
                                                    'deps': set(['catkin',
                                                                 'cititruck_description',
                                                                 'cititruck_gazebo',
                                                                 'cititruck_teleop',
                                                                 'euro_pallet',
                                                                 'gazebo_models_oru',
                                                                 'gazebo_plugins_oru',
                                                                 'gazebo_worlds_oru',
                                                                 'map_server',
                                                                 'orunav_constraint_extract',
                                                                 'orunav_conversions',
                                                                 'orunav_coordinator_fake',
                                                                 'orunav_debug',
                                                                 'orunav_fork_control',
                                                                 'orunav_generic',
                                                                 'orunav_geometry',
                                                                 'orunav_launch',
                                                                 'orunav_motion_planner',
                                                                 'orunav_mpc',
                                                                 'orunav_msgs',
                                                                 'orunav_node_utils',
                                                                 'orunav_pallet_detection_sdf',
                                                                 'orunav_params',
                                                                 'orunav_path_pool',
                                                                 'orunav_path_smoother',
                                                                 'orunav_rosbag_tools',
                                                                 'orunav_rviz',
                                                                 'orunav_trajectory_processor',
                                                                 'orunav_vehicle_execution']),
                                                    'description': 'The navigation_oru package, AASS, Orebro University',
                                                    'license': 'TODO',
                                                    'maintainers': ['Henrik Andreasson'],
                                                    'name': 'navigation_oru',
                                                    'repository': 'oru_navigation',
                                                    'status': 'released'},
                                 'orunav_constraint_extract': {'authors': '',
                                                               'deps': set(['catkin',
                                                                            'cmake_modules',
                                                                            'nav_msgs',
                                                                            'orunav_conversions',
                                                                            'orunav_generic',
                                                                            'orunav_geometry',
                                                                            'orunav_msgs',
                                                                            'orunav_rviz',
                                                                            'roscpp',
                                                                            'std_msgs',
                                                                            'tf']),
                                                               'description': 'The orunav_constraint_extract package',
                                                               'license': 'TODO',
                                                               'maintainers': ['Henrik Andreasson'],
                                                               'name': 'orunav_constraint_extract',
                                                               'repository': 'oru_navigation',
                                                               'status': 'released'},
                                 'orunav_conversions': {'authors': '',
                                                        'deps': set(['catkin',
                                                                     'orunav_msgs',
                                                                     'tf']),
                                                        'description': 'The orunav_conversions package',
                                                        'license': 'TODO',
                                                        'maintainers': ['Henrik Andreasson'],
                                                        'name': 'orunav_conversions',
                                                        'repository': 'oru_navigation',
                                                        'status': 'released'},
                                 'orunav_coordinator_fake': {'authors': '',
                                                             'deps': set(['catkin',
                                                                          'cmake_modules',
                                                                          'nav_msgs',
                                                                          'orunav_conversions',
                                                                          'orunav_generic',
                                                                          'orunav_geometry',
                                                                          'orunav_msgs',
                                                                          'orunav_rviz',
                                                                          'roscpp',
                                                                          'std_msgs',
                                                                          'visualization_msgs']),
                                                             'description': 'The orunav_coordinator_fake package',
                                                             'license': 'TODO',
                                                             'maintainers': ['Henrik Andreasson'],
                                                             'name': 'orunav_coordinator_fake',
                                                             'repository': 'oru_navigation',
                                                             'status': 'released'},
                                 'orunav_debug': {'authors': '',
                                                  'deps': set(['catkin',
                                                               'cmake_modules',
                                                               'orunav_conversions',
                                                               'orunav_generic',
                                                               'orunav_geometry',
                                                               'orunav_msgs',
                                                               'orunav_node_utils',
                                                               'orunav_rviz',
                                                               'roscpp',
                                                               'tf']),
                                                  'description': 'The orunav_debug package',
                                                  'license': 'TODO',
                                                  'maintainers': ['Henrik Andreasson'],
                                                  'name': 'orunav_debug',
                                                  'repository': 'oru_navigation',
                                                  'status': 'released'},
                                 'orunav_fork_control': {'authors': '',
                                                         'deps': set(['catkin',
                                                                      'cmake_modules',
                                                                      'orunav_generic',
                                                                      'orunav_msgs',
                                                                      'orunav_rviz',
                                                                      'roscpp',
                                                                      'std_msgs',
                                                                      'visualization_msgs']),
                                                         'description': 'The orunav_fork_control package',
                                                         'license': 'TODO',
                                                         'maintainers': ['Henrik Andreasson'],
                                                         'name': 'orunav_fork_control',
                                                         'repository': 'oru_navigation',
                                                         'status': 'released'},
                                 'orunav_generic': {'authors': '',
                                                    'deps': set(['angles',
                                                                 'catkin',
                                                                 'cmake_modules']),
                                                    'description': 'The orunav_generic package',
                                                    'license': 'TODO',
                                                    'maintainers': ['Henrik Andreasson'],
                                                    'name': 'orunav_generic',
                                                    'repository': 'oru_navigation',
                                                    'status': 'released'},
                                 'orunav_geometry': {'authors': '',
                                                     'deps': set(['angles',
                                                                  'catkin',
                                                                  'cmake_modules',
                                                                  'orunav_generic']),
                                                     'description': 'The orunav_geometry package',
                                                     'license': 'TODO',
                                                     'maintainers': ['Henrik Andreasson'],
                                                     'name': 'orunav_geometry',
                                                     'repository': 'oru_navigation',
                                                     'status': 'released'},
                                 'orunav_launch': {'authors': '',
                                                   'deps': set(['catkin']),
                                                   'description': 'The orunav_launch package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Henrik Andreasson'],
                                                   'name': 'orunav_launch',
                                                   'repository': 'oru_navigation',
                                                   'status': 'released'},
                                 'orunav_motion_planner': {'authors': '',
                                                           'deps': set(['catkin',
                                                                        'cmake_modules',
                                                                        'cv_bridge',
                                                                        'nav_msgs',
                                                                        'orunav_conversions',
                                                                        'orunav_generic',
                                                                        'orunav_geometry',
                                                                        'orunav_msgs',
                                                                        'orunav_rviz',
                                                                        'roscpp',
                                                                        'std_msgs',
                                                                        'visualization_msgs']),
                                                           'description': 'The orunav_motion_planner package, the core was developped by Marcello Cirillo',
                                                           'license': 'TODO',
                                                           'maintainers': ['Henrik Andreasson'],
                                                           'name': 'orunav_motion_planner',
                                                           'repository': 'oru_navigation',
                                                           'status': 'released'},
                                 'orunav_mpc': {'authors': '',
                                                'deps': set(['catkin',
                                                             'cmake_modules',
                                                             'nav_msgs',
                                                             'orunav_generic',
                                                             'orunav_msgs',
                                                             'roscpp',
                                                             'sensor_msgs',
                                                             'std_msgs',
                                                             'tf']),
                                                'description': 'The orunav_mpc package, originally implemented by Alexander Sherikov',
                                                'license': 'TODO',
                                                'maintainers': ['Henrik Andreasson'],
                                                'name': 'orunav_mpc',
                                                'repository': 'oru_navigation',
                                                'status': 'released'},
                                 'orunav_msgs': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'geometry_msgs',
                                                              'message_generation',
                                                              'message_runtime',
                                                              'nav_msgs',
                                                              'std_msgs']),
                                                 'description': 'The orunav_msgs package',
                                                 'license': 'TODO',
                                                 'maintainers': ['Henrik Andreasson',
                                                                 'Federico Pecora'],
                                                 'name': 'orunav_msgs',
                                                 'repository': 'oru_navigation',
                                                 'status': 'released'},
                                 'orunav_node_utils': {'authors': '',
                                                       'deps': set(['catkin',
                                                                    'cmake_modules',
                                                                    'orunav_generic',
                                                                    'orunav_msgs',
                                                                    'orunav_rviz',
                                                                    'roscpp']),
                                                       'description': 'The orunav_node_utils package',
                                                       'license': 'TODO',
                                                       'maintainers': ['Henrik Andreasson'],
                                                       'name': 'orunav_node_utils',
                                                       'repository': 'oru_navigation',
                                                       'status': 'released'},
                                 'orunav_pallet_detection_sdf': {'authors': '',
                                                                 'deps': set(['catkin',
                                                                              'cmake_modules',
                                                                              'cv_bridge',
                                                                              'nav_msgs',
                                                                              'orunav_conversions',
                                                                              'orunav_generic',
                                                                              'orunav_geometry',
                                                                              'orunav_msgs',
                                                                              'orunav_rviz',
                                                                              'pcl_ros',
                                                                              'roscpp',
                                                                              'std_msgs',
                                                                              'tf_conversions']),
                                                                 'description': 'The orunav_pallet_detection_sdf package, based on the SDF implementation by Daniel Canelhas',
                                                                 'license': 'TODO',
                                                                 'maintainers': ['Henrik Andreasson'],
                                                                 'name': 'orunav_pallet_detection_sdf',
                                                                 'repository': 'oru_navigation',
                                                                 'status': 'released'},
                                 'orunav_params': {'authors': '',
                                                   'deps': set(['catkin']),
                                                   'description': 'The orunav_params package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Henrik Andreasson'],
                                                   'name': 'orunav_params',
                                                   'repository': 'oru_navigation',
                                                   'status': 'released'},
                                 'orunav_path_pool': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'cmake_modules',
                                                                   'nav_msgs',
                                                                   'orunav_conversions',
                                                                   'orunav_generic',
                                                                   'orunav_geometry',
                                                                   'orunav_msgs',
                                                                   'orunav_rviz',
                                                                   'roscpp',
                                                                   'std_msgs',
                                                                   'visualization_msgs']),
                                                      'description': 'The orunav_path_pool package - utilize .wef files (file format that the drawing layout tool exports) - see the README.txt',
                                                      'license': 'TODO',
                                                      'maintainers': ['Henrik Andreasson'],
                                                      'name': 'orunav_path_pool',
                                                      'repository': 'oru_navigation',
                                                      'status': 'released'},
                                 'orunav_path_smoother': {'authors': '',
                                                          'deps': set(['acado',
                                                                       'catkin',
                                                                       'cmake_modules',
                                                                       'nav_msgs',
                                                                       'orunav_constraint_extract',
                                                                       'orunav_conversions',
                                                                       'orunav_generic',
                                                                       'orunav_geometry',
                                                                       'orunav_msgs',
                                                                       'orunav_rviz',
                                                                       'orunav_trajectory_processor',
                                                                       'roscpp',
                                                                       'std_msgs']),
                                                          'description': 'The orunav_path_smoother package',
                                                          'license': 'TODO',
                                                          'maintainers': ['Henrik Andreasson'],
                                                          'name': 'orunav_path_smoother',
                                                          'repository': 'oru_navigation',
                                                          'status': 'released'},
                                 'orunav_rosbag_tools': {'authors': '',
                                                         'deps': set(['catkin',
                                                                      'cmake_modules',
                                                                      'eigen_conversions',
                                                                      'nav_msgs',
                                                                      'orunav_generic',
                                                                      'pcl_conversions',
                                                                      'pcl_ros',
                                                                      'rosbag',
                                                                      'rosconsole',
                                                                      'roscpp',
                                                                      'tf',
                                                                      'tf_conversions']),
                                                         'description': 'The orunav_rosbag_tools package',
                                                         'license': 'TODO',
                                                         'maintainers': ['Henrik Andreasson'],
                                                         'name': 'orunav_rosbag_tools',
                                                         'repository': 'oru_navigation',
                                                         'status': 'released'},
                                 'orunav_rviz': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'cmake_modules',
                                                              'orunav_conversions',
                                                              'orunav_generic',
                                                              'tf',
                                                              'visualization_msgs']),
                                                 'description': 'The orunav_rviz package',
                                                 'license': 'TODO',
                                                 'maintainers': ['Henrik Andreasson'],
                                                 'name': 'orunav_rviz',
                                                 'repository': 'oru_navigation',
                                                 'status': 'released'},
                                 'orunav_trajectory_processor': {'authors': '',
                                                                 'deps': set(['catkin',
                                                                              'cmake_modules',
                                                                              'nav_msgs',
                                                                              'orunav_conversions',
                                                                              'orunav_generic',
                                                                              'orunav_geometry',
                                                                              'orunav_msgs',
                                                                              'orunav_rviz',
                                                                              'roscpp',
                                                                              'std_msgs',
                                                                              'tf']),
                                                                 'description': 'The orunav_trajectory_processor package',
                                                                 'license': 'TODO',
                                                                 'maintainers': ['Henrik Andreasson'],
                                                                 'name': 'orunav_trajectory_processor',
                                                                 'repository': 'oru_navigation',
                                                                 'status': 'released'},
                                 'orunav_vehicle_execution': {'authors': '',
                                                              'deps': set(['catkin',
                                                                           'cmake_modules',
                                                                           'laser_geometry',
                                                                           'nav_msgs',
                                                                           'orunav_constraint_extract',
                                                                           'orunav_conversions',
                                                                           'orunav_generic',
                                                                           'orunav_geometry',
                                                                           'orunav_msgs',
                                                                           'orunav_node_utils',
                                                                           'orunav_rviz',
                                                                           'orunav_trajectory_processor',
                                                                           'roscpp',
                                                                           'sensor_msgs',
                                                                           'std_msgs',
                                                                           'std_srvs',
                                                                           'tf']),
                                                              'description': 'The orunav_vehicle_execution package',
                                                              'license': 'TODO',
                                                              'maintainers': ['Henrik Andreasson',
                                                                              'Federico Pecora'],
                                                              'name': 'orunav_vehicle_execution',
                                                              'repository': 'oru_navigation',
                                                              'status': 'released'}},
                    'required_by_repositories': set(['coordination_oru_ros',
                                                     'iliad_human_perception',
                                                     'iliad_smp',
                                                     'kmo_interfaces',
                                                     'lcas_iliad',
                                                     'lcas_iliad_experiments']),
                    'requires_repositories': set(['acado',
                                                  'depth_sensors',
                                                  'velodyne_simulator8']),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/OrebroUniversity/navigation_oru-release.git',
                    'version': 'master'},
 'ouster': {'external_dependencies': set(['catkin',
                                          'geometry_msgs',
                                          'message_generation',
                                          'message_runtime',
                                          'pcl_conversions',
                                          'pcl_ros',
                                          'roscpp',
                                          'sensor_msgs',
                                          'std_msgs',
                                          'tf2',
                                          'tf2_geometry_msgs',
                                          'tf2_ros']),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ouster__ubuntu_xenial_amd64/',
            'packages': {'ouster_client': {'authors': '',
                                           'deps': set(['catkin',
                                                        'roscpp']),
                                           'description': 'The os1_client package',
                                           'license': 'BSD',
                                           'maintainers': ['Serhan Cosar'],
                                           'name': 'ouster_client',
                                           'repository': 'ouster',
                                           'status': 'released'},
                         'ouster_ros': {'authors': '',
                                        'deps': set(['catkin',
                                                     'geometry_msgs',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'ouster_client',
                                                     'pcl_conversions',
                                                     'pcl_ros',
                                                     'roscpp',
                                                     'sensor_msgs',
                                                     'std_msgs',
                                                     'tf2',
                                                     'tf2_geometry_msgs',
                                                     'tf2_ros']),
                                        'description': 'OS1 example ROS client',
                                        'license': 'BSD',
                                        'maintainers': ['Serhan Cosar'],
                                        'name': 'ouster_ros',
                                        'repository': 'ouster',
                                        'status': 'released'}},
            'required_by_repositories': set([]),
            'requires_repositories': set([]),
            'status': 'released',
            'type': 'git',
            'url': 'https://github.com/LCAS/ouster_example.git',
            'version': 'master'},
 'pcl_catkin_c11': {'external_dependencies': set(['catkin', 'roscpp']),
                    'internal_dependencies': set(['catkin_simple']),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_catkin_c11__ubuntu_xenial_amd64/',
                    'packages': {'pcl_catkin_c11': {'authors': ['Fadri Furrer'],
                                                    'deps': set(['catkin',
                                                                 'catkin_simple',
                                                                 'roscpp']),
                                                    'description': 'A catkin wrapper of the Point Cloud Library (PCL).',
                                                    'license': 'New BSD',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'pcl_catkin_c11',
                                                    'repository': 'pcl_catkin_c11',
                                                    'status': 'released'}},
                    'required_by_repositories': set(['pcl_conversions_c11',
                                                     'perception_pcl_c11',
                                                     'tradr_uol']),
                    'requires_repositories': set(['catkin_simple']),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/LCAS/pcl_catkin.git',
                    'version': 'lcas_c11'},
 'pcl_conversions_c11': {'external_dependencies': set(['catkin',
                                                       'cmake_modules',
                                                       'pcl_msgs',
                                                       'roscpp',
                                                       'sensor_msgs',
                                                       'std_msgs']),
                         'internal_dependencies': set(['pcl_catkin_c11']),
                         'jenkins_job': None,
                         'packages': {'pcl_conversions_c11': {'authors': ['William Woodall'],
                                                              'deps': set(['catkin',
                                                                           'cmake_modules',
                                                                           'pcl_catkin_c11',
                                                                           'pcl_msgs',
                                                                           'roscpp',
                                                                           'sensor_msgs',
                                                                           'std_msgs']),
                                                              'description': 'Provides conversions from PCL data types and ROS message types',
                                                              'license': 'BSD',
                                                              'maintainers': ['Marc Hanheide'],
                                                              'name': 'pcl_conversions_c11',
                                                              'repository': 'pcl_conversions_c11',
                                                              'status': 'released'}},
                         'required_by_repositories': set(['perception_pcl_c11',
                                                          'tradr_uol']),
                         'requires_repositories': set(['pcl_catkin_c11']),
                         'status': 'released',
                         'type': 'git',
                         'url': None,
                         'version': 'master'},
 'pcl_detector': {'external_dependencies': set(['catkin',
                                                'geometry_msgs',
                                                'pcl_conversions',
                                                'pcl_ros',
                                                'roscpp',
                                                'sensor_msgs',
                                                'visualization_msgs']),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_detector__ubuntu_xenial_amd64/',
                  'packages': {'object3d_detector': {'authors': ['Zhi Yan'],
                                                     'deps': set(['catkin',
                                                                  'geometry_msgs',
                                                                  'pcl_conversions',
                                                                  'pcl_ros',
                                                                  'roscpp',
                                                                  'sensor_msgs',
                                                                  'visualization_msgs']),
                                                     'description': '3D object detection in scenes scanned by 3D LiDAR.',
                                                     'license': 'BSD',
                                                     'maintainers': ['Marc Hanheide'],
                                                     'name': 'object3d_detector',
                                                     'repository': 'pcl_detector',
                                                     'status': 'released'}},
                  'required_by_repositories': set([]),
                  'requires_repositories': set([]),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/LCAS/pcl_detector.git',
                  'version': 'master'},
 'people_detection': {'external_dependencies': set(['bfl',
                                                    'catkin',
                                                    'dynamic_reconfigure',
                                                    'easy_markers',
                                                    'geometry_msgs',
                                                    'image_geometry',
                                                    'kalman_filter',
                                                    'laser_filters',
                                                    'laser_geometry',
                                                    'map_laser',
                                                    'message_filters',
                                                    'message_generation',
                                                    'message_runtime',
                                                    'roscpp',
                                                    'sensor_msgs',
                                                    'std_msgs',
                                                    'std_srvs',
                                                    'tf',
                                                    'visualization_msgs']),
                      'internal_dependencies': set(['face_detector',
                                                    'leg_detector',
                                                    'people_msgs',
                                                    'people_tracking_filter']),
                      'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__people_detection__ubuntu_xenial_amd64/',
                      'packages': {'face_detector': {'authors': ['Caroline Pantofaru'],
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
                                                                  'catkin',
                                                                  'cv_bridge',
                                                                  'dynamic_reconfigure',
                                                                  'geometry_msgs',
                                                                  'image_geometry',
                                                                  'image_transport',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'openni_launch',
                                                                  'people_msgs',
                                                                  'rosbag',
                                                                  'roscpp',
                                                                  'roslib',
                                                                  'rospy',
                                                                  'sensor_msgs',
                                                                  'std_msgs',
                                                                  'std_srvs',
                                                                  'stereo_image_proc',
                                                                  'stereo_msgs',
                                                                  'tf']),
                                                     'description': 'Face detection in images.',
                                                     'license': 'BSD',
                                                     'maintainers': ['Marc Hanheide'],
                                                     'name': 'face_detector',
                                                     'repository': 'people_detection',
                                                     'status': 'released'},
                                   'leg_detector': {'authors': ['Caroline Pantofaru'],
                                                    'deps': set(['bfl',
                                                                 'catkin',
                                                                 'dynamic_reconfigure',
                                                                 'easy_markers',
                                                                 'geometry_msgs',
                                                                 'image_geometry',
                                                                 'kalman_filter',
                                                                 'laser_filters',
                                                                 'laser_geometry',
                                                                 'map_laser',
                                                                 'people_msgs',
                                                                 'people_tracking_filter',
                                                                 'roscpp',
                                                                 'sensor_msgs',
                                                                 'std_msgs',
                                                                 'std_srvs',
                                                                 'tf',
                                                                 'visualization_msgs']),
                                                    'description': 'Leg Detector using a machine learning approach to find leg-like patterns of laser scanner readings.',
                                                    'license': 'BSD',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'leg_detector',
                                                    'repository': 'people_detection',
                                                    'status': 'released'},
                                   'people': {'authors': ['Caroline Pantofaru'],
                                              'deps': set(['catkin',
                                                           'face_detector',
                                                           'leg_detector',
                                                           'people_msgs',
                                                           'people_tracking_filter']),
                                              'description': 'The people stack holds algorithms for perceiving people from a number of sensors.',
                                              'license': 'BSD',
                                              'maintainers': ['Marc Hanheide'],
                                              'name': 'people',
                                              'repository': 'people_detection',
                                              'status': 'released'},
                                   'people_msgs': {'authors': ['Caroline Pantofaru'],
                                                   'deps': set(['catkin',
                                                                'geometry_msgs',
                                                                'message_generation',
                                                                'message_runtime',
                                                                'std_msgs']),
                                                   'description': 'Messages used by nodes in the people stack.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'people_msgs',
                                                   'repository': 'people_detection',
                                                   'status': 'released'},
                                   'people_tracking_filter': {'authors': ['Caroline Pantofaru'],
                                                              'deps': set(['bfl',
                                                                           'catkin',
                                                                           'geometry_msgs',
                                                                           'message_filters',
                                                                           'people_msgs',
                                                                           'roscpp',
                                                                           'sensor_msgs',
                                                                           'std_msgs',
                                                                           'tf']),
                                                              'description': "A collection of filtering tools for tracking people's locations",
                                                              'license': 'BSD',
                                                              'maintainers': ['Marc Hanheide'],
                                                              'name': 'people_tracking_filter',
                                                              'repository': 'people_detection',
                                                              'status': 'released'}},
                      'required_by_repositories': set(['strands_perception_people']),
                      'requires_repositories': set(['lindimp']),
                      'status': 'released',
                      'type': 'git',
                      'url': 'https://github.com/LCAS/people_detection.git',
                      'version': 'kinetic-devel'},
 'perception_pcl_c11': {'external_dependencies': set(['catkin',
                                                      'cmake_modules',
                                                      'dynamic_reconfigure',
                                                      'genmsg',
                                                      'message_filters',
                                                      'nodelet',
                                                      'nodelet_topic_tools',
                                                      'pcl_msgs',
                                                      'pluginlib',
                                                      'rosbag',
                                                      'rosconsole',
                                                      'roscpp',
                                                      'roslib',
                                                      'rostest',
                                                      'sensor_msgs',
                                                      'std_msgs',
                                                      'tf',
                                                      'tf2_eigen']),
                        'internal_dependencies': set(['pcl_catkin_c11',
                                                      'pcl_conversions_c11',
                                                      'pcl_ros_c11']),
                        'jenkins_job': None,
                        'packages': {'pcl_ros_c11': {'authors': ['Open Perception',
                                                                 'Julius Kammerl',
                                                                 'William Woodall'],
                                                     'deps': set(['catkin',
                                                                  'cmake_modules',
                                                                  'dynamic_reconfigure',
                                                                  'genmsg',
                                                                  'message_filters',
                                                                  'nodelet',
                                                                  'nodelet_topic_tools',
                                                                  'pcl_catkin_c11',
                                                                  'pcl_conversions_c11',
                                                                  'pcl_msgs',
                                                                  'pluginlib',
                                                                  'rosbag',
                                                                  'rosconsole',
                                                                  'roscpp',
                                                                  'roslib',
                                                                  'rostest',
                                                                  'sensor_msgs',
                                                                  'std_msgs',
                                                                  'tf',
                                                                  'tf2_eigen']),
                                                     'description': 'PCL (Point Cloud Library) ROS interface stack. PCL-ROS is the preferred bridge for 3D applications involving n-D Point Clouds and 3D geometry processing in ROS.',
                                                     'license': 'BSD',
                                                     'maintainers': ['Marc Hanheide'],
                                                     'name': 'pcl_ros_c11',
                                                     'repository': 'perception_pcl_c11',
                                                     'status': 'released'},
                                     'perception_pcl_c11': {'authors': ['Open Perception',
                                                                        'William Woodall',
                                                                        'Julius Kammerl'],
                                                            'deps': set(['catkin',
                                                                         'pcl_conversions_c11',
                                                                         'pcl_msgs',
                                                                         'pcl_ros_c11']),
                                                            'description': 'PCL (Point Cloud Library) ROS interface stack. PCL-ROS is the preferred bridge for 3D applications involving n-D Point Clouds and 3D geometry processing in ROS.',
                                                            'license': 'BSD',
                                                            'maintainers': ['Marc Hanheide'],
                                                            'name': 'perception_pcl_c11',
                                                            'repository': 'perception_pcl_c11',
                                                            'status': 'released'}},
                        'required_by_repositories': set(['tradr_uol']),
                        'requires_repositories': set(['pcl_catkin_c11',
                                                      'pcl_conversions_c11']),
                        'status': 'released',
                        'type': 'git',
                        'url': None,
                        'version': 'master'},
 'persistent_topics': {'external_dependencies': set(['catkin', 'rospy']),
                       'internal_dependencies': set([]),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__persistent_topics__ubuntu_xenial_amd64/',
                       'packages': {'persistent_topics': {'authors': ['Benjamin Pelletier'],
                                                          'deps': set(['catkin',
                                                                       'rospy']),
                                                          'description': 'Persists the contents of specific latched topics between roscore invocations',
                                                          'license': 'MIT',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'persistent_topics',
                                                          'repository': 'persistent_topics',
                                                          'status': 'released'}},
                       'required_by_repositories': set(['iliad_distribution',
                                                        'rasberry']),
                       'requires_repositories': set([]),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://github.com/marc-hanheide/persistent_topics.git',
                       'version': 'develop'},
 'pnp_ros': {'external_dependencies': set(['actionlib',
                                           'actionlib_msgs',
                                           'boost',
                                           'flex',
                                           'geometry_msgs',
                                           'java',
                                           'libxml++-2.6',
                                           'libxml2',
                                           'message_generation',
                                           'message_runtime',
                                           'move_base',
                                           'roscpp',
                                           'rospy',
                                           'std_msgs',
                                           'tf']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pnp_ros__ubuntu_xenial_amd64/',
             'packages': {'jarp': {'authors': [],
                                   'deps': set(['java']),
                                   'description': u'The JARP package',
                                   'license': 'GPLv2',
                                   'maintainers': ['Marc Hanheide'],
                                   'name': 'jarp',
                                   'repository': 'pnp_ros',
                                   'status': 'source'},
                          'pnp': {'authors': ['Luca Iocchi'],
                                  'deps': set(['boost',
                                               'flex',
                                               'libxml2',
                                               'roscpp']),
                                  'description': u'The PNP package',
                                  'license': 'BSD',
                                  'maintainers': ['Marc Hanheide'],
                                  'name': 'pnp',
                                  'repository': 'pnp_ros',
                                  'status': 'source'},
                          'pnp_msgs': {'authors': ['Luca Iocchi',
                                                   'Julia Nitsch'],
                                       'deps': set(['actionlib',
                                                    'actionlib_msgs',
                                                    'geometry_msgs',
                                                    'message_generation',
                                                    'message_runtime']),
                                       'description': u'The pnp_msgs package',
                                       'license': 'BSD',
                                       'maintainers': ['Marc Hanheide'],
                                       'name': 'pnp_msgs',
                                       'repository': 'pnp_ros',
                                       'status': 'source'},
                          'pnp_ros': {'authors': ['Luca Iocchi',
                                                  'Julia Nitsch'],
                                      'deps': set(['actionlib',
                                                   'pnp',
                                                   'pnp_msgs',
                                                   'roscpp',
                                                   'rospy']),
                                      'description': u'The PNP ros package',
                                      'license': 'BSD',
                                      'maintainers': ['Marc Hanheide'],
                                      'name': 'pnp_ros',
                                      'repository': 'pnp_ros',
                                      'status': 'source'},
                          'pnp_rosplan': {'authors': [],
                                          'deps': set(['pnp_ros',
                                                       'roscpp',
                                                       'rospy',
                                                       'std_msgs']),
                                          'description': u'The PNP-ROSPlan package',
                                          'license': 'TODO',
                                          'maintainers': ['valerio'],
                                          'name': 'pnp_rosplan',
                                          'repository': 'pnp_ros',
                                          'status': 'source'},
                          'pnpgen': {'authors': ['Luca Iocchi'],
                                     'deps': set(['boost',
                                                  'flex',
                                                  'libxml++-2.6',
                                                  'libxml2',
                                                  'pnp',
                                                  'roscpp']),
                                     'description': u'The PNPgen package',
                                     'license': 'BSD',
                                     'maintainers': ['Marc Hanheide'],
                                     'name': 'pnpgen',
                                     'repository': 'pnp_ros',
                                     'status': 'source'},
                          'rp_action': {'authors': ['Luca Iocchi',
                                                    'Julia Nitsch'],
                                        'deps': set(['actionlib',
                                                     'move_base',
                                                     'pnp_ros',
                                                     'roscpp',
                                                     'rospy',
                                                     'rp_action_msgs',
                                                     'std_msgs',
                                                     'tf']),
                                        'description': u'The rp_action package',
                                        'license': 'BSD',
                                        'maintainers': ['Marc Hanheide'],
                                        'name': 'rp_action',
                                        'repository': 'pnp_ros',
                                        'status': 'source'},
                          'rp_action_msgs': {'authors': ['Luca Iocchi',
                                                         'Julia Nitsch'],
                                             'deps': set(['actionlib',
                                                          'actionlib_msgs',
                                                          'message_generation']),
                                             'description': u'The rp_action_msgs package',
                                             'license': 'BSD',
                                             'maintainers': ['Marc Hanheide'],
                                             'name': 'rp_action_msgs',
                                             'repository': 'pnp_ros',
                                             'status': 'source'},
                          'tug_example_actions': {'authors': ['Luca Iocchi'],
                                                  'deps': set(['actionlib',
                                                               'roscpp',
                                                               'tf',
                                                               'tug_example_msgs']),
                                                  'description': u'The tug_example_actions package',
                                                  'license': 'TODO',
                                                  'maintainers': ['jnitsch'],
                                                  'name': 'tug_example_actions',
                                                  'repository': 'pnp_ros',
                                                  'status': 'source'},
                          'tug_example_msgs': {'authors': ['Luca Iocchi'],
                                               'deps': set(['actionlib',
                                                            'actionlib_msgs',
                                                            'message_generation',
                                                            'message_runtime']),
                                               'description': u'The tug_example_msgs package',
                                               'license': 'TODO',
                                               'maintainers': ['jnitsch'],
                                               'name': 'tug_example_msgs',
                                               'repository': 'pnp_ros',
                                               'status': 'source'},
                          'tug_example_pnp_server': {'authors': ['Luca Iocchi'],
                                                     'deps': set(['actionlib',
                                                                  'pnp_ros',
                                                                  'roscpp',
                                                                  'tf',
                                                                  'tug_example_msgs']),
                                                     'description': u'The tug_example_pnp_server package',
                                                     'license': 'TODO',
                                                     'maintainers': ['jnitsch'],
                                                     'name': 'tug_example_pnp_server',
                                                     'repository': 'pnp_ros',
                                                     'status': 'source'}},
             'required_by_repositories': set([]),
             'requires_repositories': set([]),
             'status': 'source',
             'type': 'git',
             'url': 'https://github.com/marc-hanheide/PetriNetPlans.git',
             'version': 'catkinised'},
 'rasberry': {'external_dependencies': set(['actionlib',
                                            'amcl',
                                            'dwa_local_planner',
                                            'dynamic_reconfigure',
                                            'eband_local_planner',
                                            'fake_localization',
                                            'gazebo8_msgs',
                                            'gazebo8_plugins',
                                            'gazebo8_ros',
                                            'geometry_msgs',
                                            'gmapping',
                                            'ira_laser_tools',
                                            'map_server',
                                            'message_filters',
                                            'message_generation',
                                            'message_runtime',
                                            'move_base',
                                            'move_base_msgs',
                                            'nav_msgs',
                                            'nmea_msgs',
                                            'nmea_navsat_driver',
                                            'python-serial',
                                            'python-webpy',
                                            'razor_imu_9dof',
                                            'robot_localization',
                                            'robot_pose_publisher',
                                            'robot_state_publisher',
                                            'rosbag',
                                            'roscpp',
                                            'roslib',
                                            'rospy',
                                            'rviz',
                                            'sensor_msgs',
                                            'std_msgs',
                                            'std_srvs',
                                            'teb_local_planner',
                                            'tf',
                                            'topic_tools',
                                            'tuw_voronoi_graph',
                                            'urg_node',
                                            'xacro',
                                            'xsens_driver']),
              'internal_dependencies': set(['bayes_people_tracker',
                                            'contact_monitor',
                                            'marvelmind_nav',
                                            'mongodb_store',
                                            'monitored_navigation',
                                            'persistent_topics',
                                            'rasberry_bringup',
                                            'rasberry_coordination',
                                            'rasberry_des',
                                            'rasberry_gazebo',
                                            'rasberry_move_base',
                                            'rasberry_navigation',
                                            'rasberry_optimise',
                                            'rasberry_people_perception',
                                            'rosbridge_server',
                                            'rosduct',
                                            'sentor',
                                            'slackeros',
                                            'strands_executive_msgs',
                                            'strands_navigation_msgs',
                                            'thorvald_base',
                                            'thorvald_description',
                                            'thorvald_teleop',
                                            'thorvald_twist_mux',
                                            'topological_navigation',
                                            'um7']),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rasberry__ubuntu_xenial_amd64/',
              'packages': {'polytunnel_navigation_actions': {'authors': [],
                                                             'deps': set(['actionlib',
                                                                          'dynamic_reconfigure',
                                                                          'message_generation',
                                                                          'message_runtime',
                                                                          'move_base_msgs',
                                                                          'nav_msgs',
                                                                          'rospy',
                                                                          'topological_navigation']),
                                                             'description': u'The polytunnel_navigation_actions package',
                                                             'license': 'MIT',
                                                             'maintainers': ['Jaime Pulido Fentanes'],
                                                             'name': 'polytunnel_navigation_actions',
                                                             'repository': 'rasberry',
                                                             'status': 'source'},
                           'rasberry': {'authors': [],
                                        'deps': set(['rasberry_des',
                                                     'rasberry_gazebo',
                                                     'rasberry_navigation',
                                                     'thorvald_description']),
                                        'description': u'The rasberry package',
                                        'license': 'TODO',
                                        'maintainers': ['Marc Hanheide'],
                                        'name': 'rasberry',
                                        'repository': 'rasberry',
                                        'status': 'source'},
                           'rasberry_bringup': {'authors': ['Marc Hanheide',
                                                            'gpdas'],
                                                'deps': set(['gazebo8_ros',
                                                             'gmapping',
                                                             'marvelmind_nav',
                                                             'mongodb_store',
                                                             'persistent_topics',
                                                             'rasberry_coordination',
                                                             'rasberry_gazebo',
                                                             'rasberry_move_base',
                                                             'rasberry_navigation',
                                                             'rasberry_people_perception',
                                                             'rospy',
                                                             'rviz',
                                                             'sentor',
                                                             'slackeros',
                                                             'thorvald_base',
                                                             'thorvald_description',
                                                             'thorvald_teleop',
                                                             'thorvald_twist_mux',
                                                             'um7',
                                                             'urg_node',
                                                             'xsens_driver']),
                                                'description': u'The rasberry_bringup package',
                                                'license': 'MIT',
                                                'maintainers': ['Marc Hanheide'],
                                                'name': 'rasberry_bringup',
                                                'repository': 'rasberry',
                                                'status': 'source'},
                           'rasberry_compliance': {'authors': [],
                                                   'deps': set(['geometry_msgs',
                                                                'nav_msgs',
                                                                'roscpp',
                                                                'std_msgs']),
                                                   'description': u'The rasberry_compliance package',
                                                   'license': 'TODO',
                                                   'maintainers': ['pratik'],
                                                   'name': 'rasberry_compliance',
                                                   'repository': 'rasberry',
                                                   'status': 'source'},
                           'rasberry_coordination': {'authors': ['gpdas'],
                                                     'deps': set(['actionlib',
                                                                  'geometry_msgs',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'rasberry_des',
                                                                  'rasberry_people_perception',
                                                                  'rosbridge_server',
                                                                  'rosduct',
                                                                  'rospy',
                                                                  'std_msgs',
                                                                  'std_srvs',
                                                                  'strands_executive_msgs',
                                                                  'strands_navigation_msgs',
                                                                  'topic_tools',
                                                                  'topological_navigation']),
                                                     'description': u'The rasberry_coordination package',
                                                     'license': 'TODO',
                                                     'maintainers': ['marc'],
                                                     'name': 'rasberry_coordination',
                                                     'repository': 'rasberry',
                                                     'status': 'source'},
                           'rasberry_des': {'authors': ['gpdas'],
                                            'deps': set(['rospy',
                                                         'strands_navigation_msgs',
                                                         'topological_navigation']),
                                            'description': u'The rasberry_des package',
                                            'license': 'TODO',
                                            'maintainers': ['gpdas'],
                                            'name': 'rasberry_des',
                                            'repository': 'rasberry',
                                            'status': 'source'},
                           'rasberry_gazebo': {'authors': ['Marc Hanheide',
                                                           'Adam Binch',
                                                           'Jaime Pulido Fentanes'],
                                               'deps': set(['amcl',
                                                            'fake_localization',
                                                            'gazebo8_plugins',
                                                            'gazebo8_ros',
                                                            'geometry_msgs',
                                                            'map_server',
                                                            'move_base',
                                                            'razor_imu_9dof',
                                                            'robot_localization',
                                                            'robot_state_publisher',
                                                            'rospy',
                                                            'std_msgs',
                                                            'tf',
                                                            'xacro']),
                                               'description': u'The rasberry_gazebo package',
                                               'license': 'MIT',
                                               'maintainers': ['Marc Hanheide'],
                                               'name': 'rasberry_gazebo',
                                               'repository': 'rasberry',
                                               'status': 'source'},
                           'rasberry_han': {'authors': [],
                                            'deps': set(['bayes_people_tracker',
                                                         'dynamic_reconfigure',
                                                         'geometry_msgs',
                                                         'nav_msgs',
                                                         'rasberry_optimise',
                                                         'std_msgs',
                                                         'tf']),
                                            'description': u'This packages provides some people aware navigation nodes',
                                            'license': 'MIT',
                                            'maintainers': ['Jose Mayoral'],
                                            'name': 'rasberry_han',
                                            'repository': 'rasberry',
                                            'status': 'source'},
                           'rasberry_move_base': {'authors': ['Jaime Pulido Fentanes'],
                                                  'deps': set(['dwa_local_planner',
                                                               'eband_local_planner',
                                                               'move_base',
                                                               'robot_pose_publisher',
                                                               'teb_local_planner',
                                                               'tf']),
                                                  'description': u'The rasberry_move_base package',
                                                  'license': 'MIT',
                                                  'maintainers': ['Jaime Pulido Fentanes'],
                                                  'name': 'rasberry_move_base',
                                                  'repository': 'rasberry',
                                                  'status': 'source'},
                           'rasberry_navigation': {'authors': [],
                                                   'deps': set(['amcl',
                                                                'geometry_msgs',
                                                                'ira_laser_tools',
                                                                'map_server',
                                                                'monitored_navigation',
                                                                'nav_msgs',
                                                                'nmea_msgs',
                                                                'nmea_navsat_driver',
                                                                'python-serial',
                                                                'rasberry_move_base',
                                                                'robot_localization',
                                                                'rospy',
                                                                'sensor_msgs',
                                                                'std_msgs',
                                                                'tf',
                                                                'topological_navigation',
                                                                'xsens_driver']),
                                                   'description': u'The rasberry_navigation package',
                                                   'license': 'MIT',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'rasberry_navigation',
                                                   'repository': 'rasberry',
                                                   'status': 'source'},
                           'rasberry_optimise': {'authors': [],
                                                 'deps': set(['actionlib',
                                                              'contact_monitor',
                                                              'dynamic_reconfigure',
                                                              'fake_localization',
                                                              'gazebo8_msgs',
                                                              'geometry_msgs',
                                                              'message_filters',
                                                              'mongodb_store',
                                                              'nav_msgs',
                                                              'rasberry_bringup',
                                                              'rasberry_move_base',
                                                              'rasberry_navigation',
                                                              'rosbag',
                                                              'roslib',
                                                              'rospy',
                                                              'rviz',
                                                              'std_srvs',
                                                              'strands_navigation_msgs',
                                                              'tf',
                                                              'topic_tools',
                                                              'topological_navigation']),
                                                 'description': u'The rasberry_optimise package',
                                                 'license': 'TODO',
                                                 'maintainers': ['adam'],
                                                 'name': 'rasberry_optimise',
                                                 'repository': 'rasberry',
                                                 'status': 'source'},
                           'rasberry_people_perception': {'authors': [],
                                                          'deps': set(['bayes_people_tracker',
                                                                       'geometry_msgs',
                                                                       'marvelmind_nav',
                                                                       'message_generation',
                                                                       'message_runtime',
                                                                       'roscpp',
                                                                       'rospy',
                                                                       'std_msgs',
                                                                       'strands_navigation_msgs',
                                                                       'tf',
                                                                       'topological_navigation']),
                                                          'description': u'The rasberry_people_perception package',
                                                          'license': 'TODO',
                                                          'maintainers': ['vicky'],
                                                          'name': 'rasberry_people_perception',
                                                          'repository': 'rasberry',
                                                          'status': 'source'},
                           'rasberry_topological_utils': {'authors': [],
                                                          'deps': set(['mongodb_store',
                                                                       'rasberry_navigation',
                                                                       'rospy',
                                                                       'rviz',
                                                                       'std_msgs',
                                                                       'tf',
                                                                       'tuw_voronoi_graph']),
                                                          'description': u'The rasberry_topological_utils package',
                                                          'license': 'TODO',
                                                          'maintainers': ['Adam Binch'],
                                                          'name': 'rasberry_topological_utils',
                                                          'repository': 'rasberry',
                                                          'status': 'source'},
                           'rasberry_uv': {'authors': ['gpdas'],
                                           'deps': set(['actionlib',
                                                        'geometry_msgs',
                                                        'rasberry_navigation',
                                                        'rasberry_people_perception',
                                                        'rospy',
                                                        'sensor_msgs',
                                                        'std_srvs',
                                                        'topological_navigation']),
                                           'description': u'The rasberry_uv package',
                                           'license': 'TODO',
                                           'maintainers': ['marc-hanheide'],
                                           'name': 'rasberry_uv',
                                           'repository': 'rasberry',
                                           'status': 'source'},
                           'toc': {'authors': [],
                                   'deps': set(['message_generation',
                                                'python-webpy',
                                                'rosbridge_server',
                                                'rospy',
                                                'thorvald_base']),
                                   'description': u'The toc package',
                                   'license': 'MIT',
                                   'maintainers': ['Marc Hanheide'],
                                   'name': 'toc',
                                   'repository': 'rasberry',
                                   'status': 'source'}},
              'required_by_repositories': set(['ncnr_uol']),
              'requires_repositories': set(['gazebo_contact_monitor',
                                            'marvelmind_nav_lcas',
                                            'mongodb_store',
                                            'persistent_topics',
                                            'rosbridge_suite_lcas',
                                            'rosduct',
                                            'sentor',
                                            'slackeros',
                                            'strands_executive',
                                            'strands_navigation',
                                            'strands_perception_people',
                                            'thorvald',
                                            'um7']),
              'status': 'source',
              'type': 'git',
              'url': 'https://github.com/LCAS/RASberry.git',
              'version': 'master'},
 'realsense_ros': {'external_dependencies': set(['catkin',
                                                 'cv_bridge',
                                                 'diagnostic_updater',
                                                 'dynamic_reconfigure',
                                                 'genmsg',
                                                 'image_transport',
                                                 'message_generation',
                                                 'message_runtime',
                                                 'nav_msgs',
                                                 'nodelet',
                                                 'roscpp',
                                                 'rostest',
                                                 'sensor_msgs',
                                                 'std_msgs',
                                                 'tf']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__realsense_ros__ubuntu_xenial_amd64/',
                   'packages': {'ddynamic_reconfigure': {'authors': ['Noam Dori'],
                                                         'deps': set(['catkin',
                                                                      'dynamic_reconfigure',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'roscpp',
                                                                      'rostest',
                                                                      'std_msgs']),
                                                         'description': 'The ddynamic_reconfigure package',
                                                         'license': 'BSD',
                                                         'maintainers': ['Raymond Kirk'],
                                                         'name': 'ddynamic_reconfigure',
                                                         'repository': 'realsense_ros',
                                                         'status': 'released'},
                                'realsense2_camera': {'authors': ['Sergey Dorodnicov',
                                                                  'Doron Hirshberg'],
                                                      'deps': set(['catkin',
                                                                   'cv_bridge',
                                                                   'ddynamic_reconfigure',
                                                                   'diagnostic_updater',
                                                                   'genmsg',
                                                                   'image_transport',
                                                                   'message_runtime',
                                                                   'nav_msgs',
                                                                   'nodelet',
                                                                   'roscpp',
                                                                   'sensor_msgs',
                                                                   'std_msgs',
                                                                   'tf']),
                                                      'description': 'RealSense Camera package allowing access to Intel 3D D400 cameras',
                                                      'license': 'Apache 2.0',
                                                      'maintainers': ['Raymond Kirk'],
                                                      'name': 'realsense2_camera',
                                                      'repository': 'realsense_ros',
                                                      'status': 'released'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/realsense.git',
                   'version': 'development'},
 'rgbd_gpu_detector': {'external_dependencies': set(['catkin',
                                                     'cmake_modules',
                                                     'cv_bridge',
                                                     'image_geometry',
                                                     'message_filters',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'nodelet',
                                                     'roscpp',
                                                     'roslib',
                                                     'rospy',
                                                     'std_msgs']),
                       'internal_dependencies': set(['spencer_tracking_msgs',
                                                     'spencer_vision_msgs']),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rgbd_gpu_detector__ubuntu_xenial_amd64/',
                       'packages': {'rgbd_gpu_person_detector': {'authors': '',
                                                                 'deps': set(['catkin',
                                                                              'cmake_modules',
                                                                              'cv_bridge',
                                                                              'image_geometry',
                                                                              'message_filters',
                                                                              'message_generation',
                                                                              'message_runtime',
                                                                              'nodelet',
                                                                              'roscpp',
                                                                              'roslib',
                                                                              'rospy',
                                                                              'spencer_tracking_msgs',
                                                                              'spencer_vision_msgs',
                                                                              'std_msgs']),
                                                                 'description': 'GPU-accelerated person detector for RGB-D sensors',
                                                                 'license': 'Proprietary',
                                                                 'maintainers': ['Linder Timm (CR/AER)'],
                                                                 'name': 'rgbd_gpu_person_detector',
                                                                 'repository': 'rgbd_gpu_detector',
                                                                 'status': 'released'}},
                       'required_by_repositories': set([]),
                       'requires_repositories': set(['spencer_people_tracking']),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://gitsvn-nt.oru.se/linder/rgbd_gpu_detector.git',
                       'version': 'iliad-master'},
 'robomongo_ros': {'external_dependencies': set(['catkin',
                                                 'libogre-dev',
                                                 'libqt4-dev',
                                                 'rosconsole',
                                                 'roscpp',
                                                 'roscpp_serialization',
                                                 'rostime',
                                                 'rqt_rviz',
                                                 'rviz',
                                                 'scons']),
                   'internal_dependencies': set(['mongodb_store']),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robomongo_ros__ubuntu_xenial_amd64/',
                   'packages': {'robomongo': {'authors': [],
                                              'deps': set(['catkin',
                                                           'libogre-dev',
                                                           'libqt4-dev',
                                                           'mongodb_store',
                                                           'rosconsole',
                                                           'roscpp',
                                                           'roscpp_serialization',
                                                           'rostime',
                                                           'rqt_rviz',
                                                           'rviz',
                                                           'scons']),
                                              'description': u'Robomongo Interface for MongoDB with support for visualizing serialized ROS messages',
                                              'license': 'BSD',
                                              'maintainers': ['Nils Bore'],
                                              'name': 'robomongo',
                                              'repository': 'robomongo_ros',
                                              'status': 'source'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set(['mongodb_store']),
                   'status': 'source',
                   'type': 'git',
                   'url': 'https://github.com/strands-project/robomongo.git',
                   'version': 'master'},
 'robot_blockly': {'external_dependencies': set(['catkin',
                                                 'message_generation',
                                                 'message_runtime',
                                                 'rospy',
                                                 'std_msgs']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robot_blockly__ubuntu_xenial_amd64/',
                   'packages': {'robot_blockly': {'authors': ['Marc Hanheide',
                                                              'Paul Baxter',
                                                              u'Alejandro Hern\xe1ndez Cordero',
                                                              u'V\xedctor Mayoral Vilches'],
                                                  'deps': set(['catkin',
                                                               'message_generation',
                                                               'message_runtime',
                                                               'rospy',
                                                               'std_msgs']),
                                                  'description': 'A ROS package that simplifies robot interaction using web interfaces',
                                                  'license': 'GPLv3',
                                                  'maintainers': ['Marc Hanheide',
                                                                  'Paul Baxter'],
                                                  'name': 'robot_blockly',
                                                  'repository': 'robot_blockly',
                                                  'status': 'released'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/robot_blockly.git',
                   'version': 'master'},
 'ros_web_apis': {'external_dependencies': set(['cv_bridge',
                                                'geometry_msgs',
                                                'message_generation',
                                                'message_runtime',
                                                'python-requests',
                                                'rospy',
                                                'sensor_msgs',
                                                'std_msgs']),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ros_web_apis__ubuntu_xenial_amd64/',
                  'packages': {'ms_face_api': {'authors': ['Marc Hanheide',
                                                           'Xuan Hu'],
                                               'deps': set(['cv_bridge',
                                                            'geometry_msgs',
                                                            'message_generation',
                                                            'message_runtime',
                                                            'python-requests',
                                                            'rospy',
                                                            'sensor_msgs',
                                                            'std_msgs']),
                                               'description': u'The ms_face_api package',
                                               'license': 'MIT',
                                               'maintainers': ['Marc Hanheide'],
                                               'name': 'ms_face_api',
                                               'repository': 'ros_web_apis',
                                               'status': 'source'}},
                  'required_by_repositories': set([]),
                  'requires_repositories': set([]),
                  'status': 'source',
                  'type': 'git',
                  'url': 'https://github.com/LCAS/ros_web_apis.git',
                  'version': 'master'},
 'rosbridge_suite_lcas': {'external_dependencies': set(['actionlib_msgs',
                                                        'catkin',
                                                        'diagnostic_msgs',
                                                        'geometry_msgs',
                                                        'message_generation',
                                                        'message_runtime',
                                                        'nav_msgs',
                                                        'rosauth',
                                                        'roscpp',
                                                        'rosgraph',
                                                        'rosnode',
                                                        'rospy',
                                                        'rospy_tutorials',
                                                        'rosservice',
                                                        'rostest',
                                                        'rostopic',
                                                        'sensor_msgs',
                                                        'std_msgs',
                                                        'std_srvs',
                                                        'stereo_msgs',
                                                        'tf2_msgs',
                                                        'trajectory_msgs',
                                                        'visualization_msgs']),
                          'internal_dependencies': set([]),
                          'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosbridge_suite_lcas__ubuntu_xenial_amd64/',
                          'packages': {'rosapi': {'authors': ['Jonathan Mace'],
                                                  'deps': set(['catkin',
                                                               'message_generation',
                                                               'message_runtime',
                                                               'rosbridge_library',
                                                               'rosgraph',
                                                               'rosnode',
                                                               'rospy']),
                                                  'description': 'Provides service calls for getting ros meta-information, like list of topics, services, params, etc.',
                                                  'license': 'BSD',
                                                  'maintainers': ['Marc Hanheide',
                                                                  'Marc Hanheide'],
                                                  'name': 'rosapi',
                                                  'repository': 'rosbridge_suite_lcas',
                                                  'status': 'released'},
                                       'rosbridge_library': {'authors': ['Jonathan Mace'],
                                                             'deps': set(['actionlib_msgs',
                                                                          'catkin',
                                                                          'diagnostic_msgs',
                                                                          'geometry_msgs',
                                                                          'message_generation',
                                                                          'message_runtime',
                                                                          'nav_msgs',
                                                                          'roscpp',
                                                                          'rosgraph',
                                                                          'rospy',
                                                                          'rospy_tutorials',
                                                                          'rosservice',
                                                                          'rostest',
                                                                          'rostopic',
                                                                          'sensor_msgs',
                                                                          'std_msgs',
                                                                          'std_srvs',
                                                                          'stereo_msgs',
                                                                          'tf2_msgs',
                                                                          'trajectory_msgs',
                                                                          'visualization_msgs']),
                                                             'description': 'The core rosbridge package, repsonsible for interpreting JSON andperforming the appropriate ROS action, like subscribe, publish, call service, and interact with params.',
                                                             'license': 'BSD',
                                                             'maintainers': ['Marc Hanheide',
                                                                             'Marc Hanheide'],
                                                             'name': 'rosbridge_library',
                                                             'repository': 'rosbridge_suite_lcas',
                                                             'status': 'released'},
                                       'rosbridge_msgs': {'authors': ['Hans-Joachim Krauch'],
                                                          'deps': set(['catkin',
                                                                       'message_generation',
                                                                       'message_runtime',
                                                                       'std_msgs']),
                                                          'description': 'Package containing message files',
                                                          'license': 'BSD',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'rosbridge_msgs',
                                                          'repository': 'rosbridge_suite_lcas',
                                                          'status': 'released'},
                                       'rosbridge_server': {'authors': ['Jonathan Mace'],
                                                            'deps': set(['catkin',
                                                                         'rosapi',
                                                                         'rosauth',
                                                                         'rosbridge_library',
                                                                         'rosbridge_msgs',
                                                                         'rospy',
                                                                         'rostest']),
                                                            'description': 'A WebSocket interface to rosbridge.',
                                                            'license': 'BSD',
                                                            'maintainers': ['Marc Hanheide',
                                                                            'Marc Hanheide'],
                                                            'name': 'rosbridge_server',
                                                            'repository': 'rosbridge_suite_lcas',
                                                            'status': 'released'},
                                       'rosbridge_suite': {'authors': ['Jonathan Mace'],
                                                           'deps': set(['catkin',
                                                                        'rosapi',
                                                                        'rosbridge_library',
                                                                        'rosbridge_server']),
                                                           'description': 'Rosbridge provides a JSON API to ROS functionality for non-ROS programs. There are a variety of front ends that interface with rosbridge, including a WebSocket server for web browsers to interact with. Rosbridge_suite is a meta-package containing rosbridge, various front end packages for rosbridge like a WebSocket package, and helper packages.',
                                                           'license': 'BSD',
                                                           'maintainers': ['Marc Hanheide',
                                                                           'Marc Hanheide'],
                                                           'name': 'rosbridge_suite',
                                                           'repository': 'rosbridge_suite_lcas',
                                                           'status': 'released'}},
                          'required_by_repositories': set(['rasberry',
                                                           'strands_ui',
                                                           'strands_webtools']),
                          'requires_repositories': set([]),
                          'status': 'released',
                          'type': 'git',
                          'url': 'https://github.com/LCAS/rosbridge_suite.git',
                          'version': 'develop'},
 'rosduct': {'external_dependencies': set(['catkin',
                                           'message_generation',
                                           'message_runtime',
                                           'rospy',
                                           'std_msgs']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosduct__ubuntu_xenial_amd64/',
             'packages': {'rosduct': {'authors': ['Sammy Pfeiffer'],
                                      'deps': set(['catkin',
                                                   'message_generation',
                                                   'message_runtime',
                                                   'rospy',
                                                   'std_msgs']),
                                      'description': 'ROSduct, the duct of ROS messages. ROSduct acts as a proxy to expose ROS topics, services and parameters from a remote roscore into a local roscore via the [rosbridge protocol](https://github.com/RobotWebTools/rosbridge_suite/blob/develop/ROSBRIDGE_PROTOCOL.md).',
                                      'license': 'BSD',
                                      'maintainers': ['Marc Hanheide'],
                                      'name': 'rosduct',
                                      'repository': 'rosduct',
                                      'status': 'released'}},
             'required_by_repositories': set(['iliad_distribution',
                                              'rasberry']),
             'requires_repositories': set([]),
             'status': 'released',
             'type': 'git',
             'url': 'https://github.com/LCAS/rosduct.git',
             'version': 'master'},
 'sandbox': {'external_dependencies': set(['catkin']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sandbox__ubuntu_xenial_amd64/',
             'packages': {'catkin_test_pkg': {'authors': '',
                                              'deps': set(['catkin']),
                                              'description': 'The catkin_test_pkg package',
                                              'license': 'TODO',
                                              'maintainers': ['marc'],
                                              'name': 'catkin_test_pkg',
                                              'repository': 'sandbox',
                                              'status': 'released'}},
             'required_by_repositories': set([]),
             'requires_repositories': set([]),
             'status': 'released',
             'type': 'git',
             'url': 'https://github.com/LCAS/sandbox.git',
             'version': 'master'},
 'scitos_2d_navigation': {'external_dependencies': set(['amcl', 'move_base']),
                          'internal_dependencies': set([]),
                          'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_2d_navigation__ubuntu_xenial_amd64/',
                          'packages': {'scitos_2d_navigation': {'authors': ['Nils Bore',
                                                                            'Bruno Lacerda'],
                                                                'deps': set(['amcl',
                                                                             'move_base']),
                                                                'description': u'This package contains components for using the ROS move base together\n    with the Scitos G5 robot.',
                                                                'license': 'BSD',
                                                                'maintainers': ['nbore'],
                                                                'name': 'scitos_2d_navigation',
                                                                'repository': 'scitos_2d_navigation',
                                                                'status': 'source'}},
                          'required_by_repositories': set([]),
                          'requires_repositories': set([]),
                          'status': 'source',
                          'type': 'git',
                          'url': 'https://github.com/strands-project/scitos_2d_navigation.git',
                          'version': 'hydro-devel'},
 'scitos_apps': {'external_dependencies': set(['actionlib',
                                               'actionlib_msgs',
                                               'catkin',
                                               'cv_bridge',
                                               'dynamic_reconfigure',
                                               'geometry_msgs',
                                               'image_transport',
                                               'joy',
                                               'message_generation',
                                               'message_runtime',
                                               'move_base_msgs',
                                               'nav_msgs',
                                               'roscpp',
                                               'roslib',
                                               'rospy',
                                               'rqt_gui',
                                               'rqt_gui_cpp',
                                               'rqt_robot_dashboard',
                                               'sensor_msgs',
                                               'std_msgs',
                                               'tf',
                                               'yocs_cmd_vel_mux']),
                 'internal_dependencies': set(['mongodb_store',
                                               'scitos_msgs',
                                               'scitos_teleop']),
                 'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_apps__ubuntu_xenial_amd64/',
                 'packages': {'ptu_follow_frame': {'authors': ['Chris Burbridge'],
                                                   'deps': set(['catkin',
                                                                'message_generation',
                                                                'rospy',
                                                                'sensor_msgs',
                                                                'tf']),
                                                   'description': 'The ptu_follow_frame package provides a node that keeps the PTU targeted at the origin of a given frame.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Chris Burbridge'],
                                                   'name': 'ptu_follow_frame',
                                                   'repository': 'scitos_apps',
                                                   'status': 'released'},
                              'scitos_apps': {'authors': ['Christian Dondrup'],
                                              'deps': set(['catkin',
                                                           'scitos_cmd_vel_mux',
                                                           'scitos_dashboard',
                                                           'scitos_docking',
                                                           'scitos_ptu',
                                                           'scitos_teleop',
                                                           'scitos_touch']),
                                              'description': 'The scitos_apps metapackage',
                                              'license': 'MIT',
                                              'maintainers': ['Christian Dondrup'],
                                              'name': 'scitos_apps',
                                              'repository': 'scitos_apps',
                                              'status': 'released'},
                              'scitos_cmd_vel_mux': {'authors': ['Christian Dondrup'],
                                                     'deps': set(['catkin',
                                                                  'yocs_cmd_vel_mux']),
                                                     'description': 'Launch and config files for the yocs_cmd_vel_mux tailored to the scitos A5 robot.',
                                                     'license': 'MIT',
                                                     'maintainers': ['Christian Dondrup'],
                                                     'name': 'scitos_cmd_vel_mux',
                                                     'repository': 'scitos_apps',
                                                     'status': 'released'},
                              'scitos_dashboard': {'authors': ['chris burbridge'],
                                                   'deps': set(['catkin',
                                                                'roslib',
                                                                'rospy',
                                                                'rqt_gui',
                                                                'rqt_robot_dashboard',
                                                                'scitos_msgs',
                                                                'std_msgs']),
                                                   'description': 'The scitos_dashboard package providing and rqt interface for the scitos robot.',
                                                   'license': 'GPL',
                                                   'maintainers': ['chris burbridge'],
                                                   'name': 'scitos_dashboard',
                                                   'repository': 'scitos_apps',
                                                   'status': 'released'},
                              'scitos_docking': {'authors': ['gestom'],
                                                 'deps': set(['actionlib',
                                                              'actionlib_msgs',
                                                              'catkin',
                                                              'cv_bridge',
                                                              'dynamic_reconfigure',
                                                              'geometry_msgs',
                                                              'image_transport',
                                                              'message_generation',
                                                              'message_runtime',
                                                              'mongodb_store',
                                                              'move_base_msgs',
                                                              'nav_msgs',
                                                              'roscpp',
                                                              'rospy',
                                                              'scitos_msgs',
                                                              'scitos_teleop',
                                                              'sensor_msgs',
                                                              'std_msgs',
                                                              'tf']),
                                                 'description': 'The charging package providing a visual charging action service for the scitos robot.',
                                                 'license': 'MIT',
                                                 'maintainers': ['gestom'],
                                                 'name': 'scitos_docking',
                                                 'repository': 'scitos_apps',
                                                 'status': 'released'},
                              'scitos_ptu': {'authors': '',
                                             'deps': set(['actionlib',
                                                          'actionlib_msgs',
                                                          'catkin',
                                                          'message_generation',
                                                          'rospy',
                                                          'sensor_msgs']),
                                             'description': 'The scitos_ptu package',
                                             'license': 'MIT',
                                             'maintainers': ['Christian Dondrup'],
                                             'name': 'scitos_ptu',
                                             'repository': 'scitos_apps',
                                             'status': 'released'},
                              'scitos_teleop': {'authors': ['Nick Hawes',
                                                            'Christian Dondrup'],
                                                'deps': set(['catkin',
                                                             'geometry_msgs',
                                                             'joy',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'roscpp',
                                                             'rospy',
                                                             'scitos_msgs',
                                                             'sensor_msgs',
                                                             'std_msgs']),
                                                'description': 'The scitos teleoperation package',
                                                'license': 'MIT',
                                                'maintainers': ['Christian Dondrup'],
                                                'name': 'scitos_teleop',
                                                'repository': 'scitos_apps',
                                                'status': 'released'},
                              'scitos_touch': {'authors': ['Christian Dondrup'],
                                               'deps': set(['catkin',
                                                            'roscpp',
                                                            'rospy',
                                                            'rqt_gui',
                                                            'rqt_gui_cpp',
                                                            'scitos_msgs',
                                                            'std_msgs']),
                                               'description': 'Package containing nodes to meant to run on the touch screen of a Scitos A5 robot.',
                                               'license': 'MIT',
                                               'maintainers': ['Christian Dondrup'],
                                               'name': 'scitos_touch',
                                               'repository': 'scitos_apps',
                                               'status': 'released'},
                              'scitos_virtual_bumper': {'authors': ['gestom'],
                                                        'deps': set(['catkin',
                                                                     'geometry_msgs',
                                                                     'message_generation',
                                                                     'message_runtime',
                                                                     'nav_msgs',
                                                                     'roscpp',
                                                                     'rospy',
                                                                     'scitos_msgs',
                                                                     'std_msgs']),
                                                        'description': 'Puts robot on free run whenever pushed',
                                                        'license': 'WTFPL',
                                                        'maintainers': ['gestom'],
                                                        'name': 'scitos_virtual_bumper',
                                                        'repository': 'scitos_apps',
                                                        'status': 'released'}},
                 'required_by_repositories': set(['strands_hri',
                                                  'strands_morse',
                                                  'strands_navigation',
                                                  'strands_recovery_behaviours']),
                 'requires_repositories': set(['mongodb_store',
                                               'scitos_common']),
                 'status': 'released',
                 'type': 'git',
                 'url': 'https://github.com/strands-project/scitos_apps.git',
                 'version': 'hydro-devel'},
 'scitos_common': {'external_dependencies': set(['catkin',
                                                 'joint_state_publisher',
                                                 'message_generation',
                                                 'robot_pose_publisher',
                                                 'robot_state_publisher',
                                                 'std_msgs']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_common__ubuntu_xenial_amd64/',
                   'packages': {'scitos_common': {'authors': ['Lars Kunze',
                                                              'Nils Bore'],
                                                  'deps': set(['catkin',
                                                               'scitos_description',
                                                               'scitos_msgs']),
                                                  'description': "This package contains robot-specific definitions of the SCITOS robot such as the URDF description of the robot's kinematics and dynamics and 3D models of robot components.",
                                                  'license': 'BSD',
                                                  'maintainers': ['Lars Kunze'],
                                                  'name': 'scitos_common',
                                                  'repository': 'scitos_common',
                                                  'status': 'released'},
                                'scitos_description': {'authors': ['Lars Kunze',
                                                                   'Nils Bore'],
                                                       'deps': set(['catkin',
                                                                    'joint_state_publisher',
                                                                    'robot_pose_publisher',
                                                                    'robot_state_publisher']),
                                                       'description': 'The scitos_description package contains the description (mechanical, kinematic, visual, etc.) of the SCITOS robot.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Lars Kunze'],
                                                       'name': 'scitos_description',
                                                       'repository': 'scitos_common',
                                                       'status': 'released'},
                                'scitos_msgs': {'authors': ['cburbridge',
                                                            'Tom Krajnik'],
                                                'deps': set(['catkin',
                                                             'message_generation',
                                                             'std_msgs']),
                                                'description': 'Messages for the Scitos-G5 using the MIRA framework.',
                                                'license': 'MIT',
                                                'maintainers': ['cburbridge'],
                                                'name': 'scitos_msgs',
                                                'repository': 'scitos_common',
                                                'status': 'released'}},
                   'required_by_repositories': set(['lindimp',
                                                    'scitos_apps',
                                                    'scitos_drivers',
                                                    'strands_executive_behaviours',
                                                    'strands_morse',
                                                    'strands_recovery_behaviours',
                                                    'strands_social',
                                                    'strands_webtools']),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/strands-project/scitos_common.git',
                   'version': 'indigo-devel'},
 'scitos_drivers': {'external_dependencies': set(['actionlib',
                                                  'actionlib_msgs',
                                                  'catkin',
                                                  'diagnostic_msgs',
                                                  'diagnostic_updater',
                                                  'dynamic_reconfigure',
                                                  'geometry_msgs',
                                                  'nav_msgs',
                                                  'roscpp',
                                                  'rospy',
                                                  'sensor_msgs',
                                                  'std_msgs',
                                                  'std_srvs',
                                                  'tf']),
                    'internal_dependencies': set(['flir_pantilt_d46',
                                                  'scitos_bringup',
                                                  'scitos_common',
                                                  'scitos_description',
                                                  'scitos_mira',
                                                  'scitos_msgs',
                                                  'scitos_pc_monitor',
                                                  'sicks300']),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_drivers__ubuntu_xenial_amd64/',
                    'packages': {'flir_pantilt_d46': {'authors': ['Erik Karulf',
                                                                  'David V. Lu!!',
                                                                  'Chris Burbridge'],
                                                      'deps': set(['actionlib',
                                                                   'actionlib_msgs',
                                                                   'catkin',
                                                                   'diagnostic_updater',
                                                                   'roscpp',
                                                                   'rospy',
                                                                   'sensor_msgs',
                                                                   'std_msgs',
                                                                   'std_srvs']),
                                                      'description': 'Driver for the FLIR ptu46 pan/tilt, forked from wu_robotics, which was forked from player.',
                                                      'license': 'GPL',
                                                      'maintainers': ['Marc Hanheide'],
                                                      'name': 'flir_pantilt_d46',
                                                      'repository': 'scitos_drivers',
                                                      'status': 'released'},
                                 'scitos_bringup': {'authors': ['Jaime Pulido Fentanes'],
                                                    'deps': set(['catkin',
                                                                 'flir_pantilt_d46',
                                                                 'scitos_common',
                                                                 'scitos_description',
                                                                 'scitos_mira',
                                                                 'sicks300']),
                                                    'description': 'The scitos_bringup package',
                                                    'license': 'MIT',
                                                    'maintainers': ['Jaime Pulido Fentanes'],
                                                    'name': 'scitos_bringup',
                                                    'repository': 'scitos_drivers',
                                                    'status': 'released'},
                                 'scitos_drivers': {'authors': ['Marc Hanheide'],
                                                    'deps': set(['catkin',
                                                                 'flir_pantilt_d46',
                                                                 'scitos_bringup',
                                                                 'scitos_mira',
                                                                 'scitos_pc_monitor',
                                                                 'sicks300']),
                                                    'description': 'Driver for Scitos-G5 using the MIRA framework. Includes drivers for other typical Scitos Hardware, eg laser scanner.',
                                                    'license': 'GPL',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'scitos_drivers',
                                                    'repository': 'scitos_drivers',
                                                    'status': 'released'},
                                 'scitos_mira': {'authors': ['Marc Hanheide',
                                                             'Tom Krajnik'],
                                                 'deps': set(['catkin',
                                                              'dynamic_reconfigure',
                                                              'geometry_msgs',
                                                              'nav_msgs',
                                                              'roscpp',
                                                              'scitos_msgs',
                                                              'sensor_msgs',
                                                              'std_msgs',
                                                              'tf']),
                                                 'description': 'Driver for Scitos-G5 using the MIRA framework.',
                                                 'license': 'GPL',
                                                 'maintainers': ['Marc Hanheide'],
                                                 'name': 'scitos_mira',
                                                 'repository': 'scitos_drivers',
                                                 'status': 'released'},
                                 'scitos_pc_monitor': {'authors': ['Marc Hanheide'],
                                                       'deps': set(['catkin',
                                                                    'diagnostic_msgs',
                                                                    'rospy',
                                                                    'std_msgs']),
                                                       'description': 'Monitors the SCITOS embedded PC, ouputs diagnostics messages.',
                                                       'license': 'MIT',
                                                       'maintainers': ['Marc Hanheide'],
                                                       'name': 'scitos_pc_monitor',
                                                       'repository': 'scitos_drivers',
                                                       'status': 'released'}},
                    'required_by_repositories': set(['lindimp',
                                                     'strands_hri']),
                    'requires_repositories': set(['scitos_common',
                                                  'sicks300']),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/strands-project/scitos_drivers.git',
                    'version': 'kinetic-devel'},
 'sentor': {'external_dependencies': set(['catkin', 'rospy', 'rostopic']),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sentor__ubuntu_xenial_amd64/',
            'packages': {'sentor': {'authors': ['Francesco Del Duchetto'],
                                    'deps': set(['catkin',
                                                 'rospy',
                                                 'rostopic']),
                                    'description': 'The sentor package, to check that sensor messages get published',
                                    'license': 'MIT',
                                    'maintainers': ['Francesco Del Duchetto',
                                                    'Marc Hanheide'],
                                    'name': 'sentor',
                                    'repository': 'sentor',
                                    'status': 'released'}},
            'required_by_repositories': set(['rasberry']),
            'requires_repositories': set([]),
            'status': 'released',
            'type': 'git',
            'url': 'https://github.com/LCAS/sentor.git',
            'version': 'master'},
 'sicks300': {'external_dependencies': set(['catkin',
                                            'roscpp',
                                            'sensor_msgs',
                                            'tf']),
              'internal_dependencies': set([]),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sicks300__ubuntu_xenial_amd64/',
              'packages': {'sicks300': {'authors': ['Dimitri Bohlender'],
                                        'deps': set(['catkin',
                                                     'roscpp',
                                                     'sensor_msgs',
                                                     'tf']),
                                        'description': 'Driver for the SICK S300 Professional laser scanner. ROS package for reading continuous data output of the SICK S300 Professional laser scanner via RS-422. Note that it supports both the old (v.1.02) and the new (v.1.03) protocol. Please note that this is an extension of the original "fuerte" driver that was developed by the Autonomous Intelligent Systems Department at Bonn University.',
                                        'license': 'GPL',
                                        'maintainers': ['Marc Hanheide'],
                                        'name': 'sicks300',
                                        'repository': 'sicks300',
                                        'status': 'released'}},
              'required_by_repositories': set(['scitos_drivers']),
              'requires_repositories': set([]),
              'status': 'released',
              'type': 'git',
              'url': 'https://github.com/strands-project/sicks300.git',
              'version': 'master'},
 'slackeros': {'external_dependencies': set(['catkin',
                                             'message_generation',
                                             'rospy',
                                             'sensor_msgs',
                                             'std_msgs',
                                             'std_srvs']),
               'internal_dependencies': set([]),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__slackeros__ubuntu_xenial_amd64/',
               'packages': {'slackeros': {'authors': '',
                                          'deps': set(['catkin',
                                                       'message_generation',
                                                       'rospy',
                                                       'sensor_msgs',
                                                       'std_msgs',
                                                       'std_srvs']),
                                          'description': 'The slackeros package',
                                          'license': 'MIT',
                                          'maintainers': ['Marc Hanheide'],
                                          'name': 'slackeros',
                                          'repository': 'slackeros',
                                          'status': 'released'}},
               'required_by_repositories': set(['rasberry']),
               'requires_repositories': set([]),
               'status': 'released',
               'type': 'git',
               'url': 'https://github.com/marc-hanheide/slackeros.git',
               'version': 'master'},
 'spencer_people_tracking': {'external_dependencies': set(['angles',
                                                           'camera_calibration_parsers',
                                                           'catkin',
                                                           'cmake_modules',
                                                           'compressed_depth_image_transport',
                                                           'compressed_image_transport',
                                                           'cv_bridge',
                                                           'diagnostic_msgs',
                                                           'diagnostic_updater',
                                                           'dynamic_reconfigure',
                                                           'eigen_conversions',
                                                           'geometry_msgs',
                                                           'image_geometry',
                                                           'image_transport',
                                                           'jsk_rviz_plugins',
                                                           'map_server',
                                                           'message_filters',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'nav_msgs',
                                                           'nodelet',
                                                           'openni2_launch',
                                                           'pcl_conversions',
                                                           'rosbag',
                                                           'roscpp',
                                                           'roslib',
                                                           'rospy',
                                                           'rqt_gui',
                                                           'rqt_gui_py',
                                                           'rviz',
                                                           'sensor_msgs',
                                                           'std_msgs',
                                                           'tf',
                                                           'tf_conversions',
                                                           'visualization_msgs']),
                             'internal_dependencies': set([]),
                             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spencer_people_tracking__ubuntu_xenial_amd64/',
                             'packages': {'pcl_people_detector': {'authors': ['Matteo Munaro',
                                                                              'Timm Linder',
                                                                              'Timm Linder'],
                                                                  'deps': set(['catkin',
                                                                               'cmake_modules',
                                                                               'eigen_conversions',
                                                                               'pcl_conversions',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'spencer_tracking_msgs',
                                                                               'spencer_vision_msgs',
                                                                               'tf_conversions',
                                                                               'visualization_msgs']),
                                                                  'description': 'ROS wrapper for the ground-based people detector from the PCL library, based upon the implementation provided by M. Munaro, F. Basso and E. Menegatti. "Tracking people within groups with RGB-D data". In Proceedings of the International Conference on Intelligent Robots and Systems (IROS) 2012, Vilamoura (Portugal), 2012.',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'pcl_people_detector',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'released'},
                                          'rwth_ground_hog': {'authors': ['Christian Dondrup',
                                                                          'Dennis Mitzel'],
                                                              'deps': set(['catkin',
                                                                           'image_transport',
                                                                           'message_filters',
                                                                           'roscpp',
                                                                           'roslib',
                                                                           'rospy',
                                                                           'rwth_perception_people_msgs',
                                                                           'spencer_diagnostics',
                                                                           'spencer_tracking_msgs',
                                                                           'std_msgs']),
                                                              'description': 'The ground_hog package',
                                                              'license': 'GPLv3',
                                                              'maintainers': ['Christian Dondrup'],
                                                              'name': 'rwth_ground_hog',
                                                              'repository': 'spencer_people_tracking',
                                                              'status': 'released'},
                                          'rwth_ground_plane': {'authors': ['Christian Dondrup',
                                                                            'Dennis Mitzel'],
                                                                'deps': set(['catkin',
                                                                             'cv_bridge',
                                                                             'image_transport',
                                                                             'message_filters',
                                                                             'roscpp',
                                                                             'roslib',
                                                                             'rwth_perception_people_msgs',
                                                                             'sensor_msgs',
                                                                             'spencer_diagnostics',
                                                                             'std_msgs',
                                                                             'tf']),
                                                                'description': 'The rwth_ground_plane package',
                                                                'license': 'BSD',
                                                                'maintainers': ['Dennis Mitzel',
                                                                                'Christian Dondrup'],
                                                                'name': 'rwth_ground_plane',
                                                                'repository': 'spencer_people_tracking',
                                                                'status': 'released'},
                                          'rwth_perception_people_msgs': {'authors': ['Christian Dondrup',
                                                                                      'Dennis Mitzel'],
                                                                          'deps': set(['catkin',
                                                                                       'geometry_msgs',
                                                                                       'message_generation',
                                                                                       'roslib',
                                                                                       'std_msgs']),
                                                                          'description': 'The rwth_perception_people_msgs package',
                                                                          'license': 'BSD',
                                                                          'maintainers': ['Christian Dondrup'],
                                                                          'name': 'rwth_perception_people_msgs',
                                                                          'repository': 'spencer_people_tracking',
                                                                          'status': 'released'},
                                          'rwth_upper_body_detector': {'authors': ['Christian Dondrup',
                                                                                   'Dennis Mitzel'],
                                                                       'deps': set(['catkin',
                                                                                    'cv_bridge',
                                                                                    'geometry_msgs',
                                                                                    'image_transport',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rwth_perception_people_msgs',
                                                                                    'sensor_msgs',
                                                                                    'spencer_diagnostics',
                                                                                    'spencer_tracking_msgs',
                                                                                    'std_msgs']),
                                                                       'description': 'The upper_body_detector package',
                                                                       'license': 'Academic/research use only',
                                                                       'maintainers': ['Stefan Breuers'],
                                                                       'name': 'rwth_upper_body_detector',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'released'},
                                          'spencer_bagfile_tools': {'authors': '',
                                                                    'deps': set(['camera_calibration_parsers',
                                                                                 'catkin',
                                                                                 'compressed_depth_image_transport',
                                                                                 'compressed_image_transport',
                                                                                 'cv_bridge',
                                                                                 'dynamic_reconfigure',
                                                                                 'geometry_msgs',
                                                                                 'image_geometry',
                                                                                 'image_transport',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'nav_msgs',
                                                                                 'roscpp',
                                                                                 'roslib',
                                                                                 'rospy',
                                                                                 'sensor_msgs',
                                                                                 'std_msgs',
                                                                                 'tf']),
                                                                    'description': 'spencer_bagfile_tools',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'spencer_bagfile_tools',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'released'},
                                          'spencer_control_msgs': {'authors': ['Timm Linder'],
                                                                   'deps': set(['catkin',
                                                                                'message_generation',
                                                                                'message_runtime',
                                                                                'roscpp',
                                                                                'roslib',
                                                                                'std_msgs']),
                                                                   'description': 'Messages used for controlling the SPENCER robot platform.',
                                                                   'license': 'BSD',
                                                                   'maintainers': ['Timm Linder'],
                                                                   'name': 'spencer_control_msgs',
                                                                   'repository': 'spencer_people_tracking',
                                                                   'status': 'released'},
                                          'spencer_detected_person_association': {'authors': '',
                                                                                  'deps': set(['catkin',
                                                                                               'cmake_modules',
                                                                                               'eigen_conversions',
                                                                                               'message_filters',
                                                                                               'message_generation',
                                                                                               'message_runtime',
                                                                                               'nodelet',
                                                                                               'roscpp',
                                                                                               'roslib',
                                                                                               'rospy',
                                                                                               'spencer_tracking_msgs',
                                                                                               'std_msgs',
                                                                                               'tf_conversions']),
                                                                                  'description': 'Provides C++ nodelets for fusing spencer_tracking_msgs/DetectedPersons messages output by different detectors, associating detected persons with tracked persons, and associating persons detected by a single detector with fused detections in the form of spencer_tracking_msgs/CompositeDetectedPersons messages.',
                                                                                  'license': 'BSD',
                                                                                  'maintainers': ['Timm Linder'],
                                                                                  'name': 'spencer_detected_person_association',
                                                                                  'repository': 'spencer_people_tracking',
                                                                                  'status': 'released'},
                                          'spencer_detected_person_conversion': {'authors': '',
                                                                                 'deps': set(['catkin',
                                                                                              'roslib',
                                                                                              'rospy',
                                                                                              'spencer_tracking_msgs']),
                                                                                 'description': 'Converter scripts for converting geometry_msgs/PoseArray or people_msgs/PositionMeasurementArray to spencer_tracking_msgs/DetectedPersons, and vice versa.',
                                                                                 'license': 'BSD',
                                                                                 'maintainers': ['Timm Linder'],
                                                                                 'name': 'spencer_detected_person_conversion',
                                                                                 'repository': 'spencer_people_tracking',
                                                                                 'status': 'released'},
                                          'spencer_diagnostics': {'authors': ['Timm Linder'],
                                                                  'deps': set(['catkin',
                                                                               'diagnostic_msgs',
                                                                               'diagnostic_updater',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'spencer_control_msgs',
                                                                               'tf']),
                                                                  'description': 'Easy-to-use diagnostic tools (e.g. MonitoredPublisher) that publish diagnostic_msgs/DiagnosticArray messages which can be processed by diagnostic_aggregator and displayed by rqt_runtime_monitor or rqt_robot_monitor.',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'spencer_diagnostics',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'released'},
                                          'spencer_group_tracking': {'authors': ['Timm Linder'],
                                                                     'deps': set(['catkin',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'rospy',
                                                                                  'spencer_social_relation_msgs',
                                                                                  'spencer_tracking_msgs',
                                                                                  'tf']),
                                                                     'description': 'SPENCER components for tracking groups of persons',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'spencer_group_tracking',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'released'},
                                          'spencer_human_attribute_msgs': {'authors': ['Timm Linder'],
                                                                           'deps': set(['catkin',
                                                                                        'message_generation',
                                                                                        'message_runtime',
                                                                                        'roscpp',
                                                                                        'roslib',
                                                                                        'std_msgs']),
                                                                           'description': 'Messages used for Human Attribute Recognition',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_human_attribute_msgs',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'spencer_leg_detector_wrapper': {'authors': ['Timm Linder'],
                                                                           'deps': set(['catkin',
                                                                                        'roslib']),
                                                                           'description': 'Wrapper that integrates the leg_detector from wg-perception into the SPENCER people tracking framework. The leg_detector needs to be installed separately from https://github.com/wg-perception/people.',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_leg_detector_wrapper',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'spencer_people_tracking_full': {'authors': '',
                                                                           'deps': set(['catkin',
                                                                                        'pcl_people_detector',
                                                                                        'rwth_ground_hog',
                                                                                        'rwth_ground_plane',
                                                                                        'rwth_perception_people_msgs',
                                                                                        'rwth_upper_body_detector',
                                                                                        'spencer_bagfile_tools',
                                                                                        'spencer_control_msgs',
                                                                                        'spencer_detected_person_association',
                                                                                        'spencer_detected_person_conversion',
                                                                                        'spencer_diagnostics',
                                                                                        'spencer_group_tracking',
                                                                                        'spencer_human_attribute_msgs',
                                                                                        'spencer_leg_detector_wrapper',
                                                                                        'spencer_people_tracking_launch',
                                                                                        'spencer_perception_mocks',
                                                                                        'spencer_social_relation_msgs',
                                                                                        'spencer_social_relations',
                                                                                        'spencer_tracking_metrics',
                                                                                        'spencer_tracking_msgs',
                                                                                        'spencer_tracking_rviz_plugin',
                                                                                        'spencer_tracking_utils',
                                                                                        'spencer_vision_msgs',
                                                                                        'srl_laser_detectors',
                                                                                        'srl_laser_features',
                                                                                        'srl_laser_segmentation',
                                                                                        'srl_nearest_neighbor_tracker',
                                                                                        'srl_tracking_exporter',
                                                                                        'srl_tracking_logfile_import',
                                                                                        'track_annotation_tool',
                                                                                        'video_to_bagfile']),
                                                                           'description': 'A metapackage which depends on all subpackages of the SPENCER People Tracking Framework.',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_people_tracking_full',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'spencer_people_tracking_launch': {'authors': ['Timm Linder',
                                                                                         'Stefan Breuers'],
                                                                             'deps': set(['catkin',
                                                                                          'jsk_rviz_plugins',
                                                                                          'map_server',
                                                                                          'openni2_launch',
                                                                                          'roslib',
                                                                                          'spencer_detected_person_association',
                                                                                          'spencer_tracking_rviz_plugin',
                                                                                          'srl_nearest_neighbor_tracker']),
                                                                             'description': 'Launch files for multi-modal people tracking on the SPENCER robot platform',
                                                                             'license': 'BSD',
                                                                             'maintainers': ['Timm Linder'],
                                                                             'name': 'spencer_people_tracking_launch',
                                                                             'repository': 'spencer_people_tracking',
                                                                             'status': 'released'},
                                          'spencer_perception_mocks': {'authors': '',
                                                                       'deps': set(['catkin',
                                                                                    'geometry_msgs',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'sensor_msgs',
                                                                                    'spencer_human_attribute_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'spencer_vision_msgs',
                                                                                    'std_msgs']),
                                                                       'description': 'Perception Mock components for SPENCER',
                                                                       'license': 'BSD',
                                                                       'maintainers': ['Dr. Mock'],
                                                                       'name': 'spencer_perception_mocks',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'released'},
                                          'spencer_social_relation_msgs': {'authors': ['Timm Linder'],
                                                                           'deps': set(['catkin',
                                                                                        'geometry_msgs',
                                                                                        'message_generation',
                                                                                        'message_runtime',
                                                                                        'nav_msgs',
                                                                                        'roscpp',
                                                                                        'roslib',
                                                                                        'sensor_msgs',
                                                                                        'std_msgs']),
                                                                           'description': 'Messages used for Social Activity Detection and Social Relation Analysis',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_social_relation_msgs',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'spencer_social_relations': {'authors': '',
                                                                       'deps': set(['catkin',
                                                                                    'cmake_modules',
                                                                                    'eigen_conversions',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'spencer_social_relation_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'tf']),
                                                                       'description': 'Calculates various kinds of spencer_social_relation_msgs/SocialRelations from spencer_tracking_msgs/TrackedPersons',
                                                                       'license': 'BSD',
                                                                       'maintainers': ['Timm Linder'],
                                                                       'name': 'spencer_social_relations',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'released'},
                                          'spencer_tracking_metrics': {'authors': ['Timm Linder',
                                                                                   'Fabian Girrbach',
                                                                                   'Other authors (for actual CLEAR MOT and OSPA implementations)'],
                                                                       'deps': set(['catkin',
                                                                                    'message_filters',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'sensor_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'tf']),
                                                                       'description': 'Wrappers for CLEAR MOT and OSPA (multi-object tracking) metrics which use the SPENCER message definitions',
                                                                       'license': 'For research use only (PyMot licensing is unclear)',
                                                                       'maintainers': ['Timm Linder'],
                                                                       'name': 'spencer_tracking_metrics',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'released'},
                                          'spencer_tracking_msgs': {'authors': ['Timm Linder',
                                                                                'Stefan Breuers',
                                                                                'Lucas Beyer'],
                                                                    'deps': set(['catkin',
                                                                                 'geometry_msgs',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'roscpp',
                                                                                 'roslib',
                                                                                 'std_msgs']),
                                                                    'description': 'Messages used for Person Detection and Tracking',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder',
                                                                                    'Stefan Breuers',
                                                                                    'Lucas Beyer'],
                                                                    'name': 'spencer_tracking_msgs',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'released'},
                                          'spencer_tracking_rviz_plugin': {'authors': ['Timm Linder'],
                                                                           'deps': set(['catkin',
                                                                                        'roslib',
                                                                                        'rviz',
                                                                                        'spencer_human_attribute_msgs',
                                                                                        'spencer_social_relation_msgs',
                                                                                        'spencer_tracking_msgs']),
                                                                           'description': 'RViz plugin for visualizing tracked and detected persons and groups',
                                                                           'license': 'BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_tracking_rviz_plugin',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'spencer_tracking_utils': {'authors': '',
                                                                     'deps': set(['catkin',
                                                                                  'cmake_modules',
                                                                                  'eigen_conversions',
                                                                                  'nav_msgs',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'rospy',
                                                                                  'spencer_tracking_msgs',
                                                                                  'tf']),
                                                                     'description': 'Utilities for filtering spencer_tracking_msgs/TrackedPersons output of a person tracker',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'spencer_tracking_utils',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'released'},
                                          'spencer_vision_msgs': {'authors': ['Timm Linder',
                                                                              'Stefan Breuers',
                                                                              'Lucas Beyer'],
                                                                  'deps': set(['catkin',
                                                                               'geometry_msgs',
                                                                               'message_generation',
                                                                               'message_runtime',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'sensor_msgs',
                                                                               'std_msgs']),
                                                                  'description': 'Messages used for Vision-related tasks in SPENCER',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Lucas Beyer',
                                                                                  'Stefan Breuers',
                                                                                  'Timm Linder'],
                                                                  'name': 'spencer_vision_msgs',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'released'},
                                          'srl_laser_detectors': {'authors': ['Matthias Luber',
                                                                              'Kai O. Arras',
                                                                              'Timm Linder'],
                                                                  'deps': set(['catkin',
                                                                               'eigen_conversions',
                                                                               'message_filters',
                                                                               'message_generation',
                                                                               'message_runtime',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'sensor_msgs',
                                                                               'spencer_diagnostics',
                                                                               'spencer_tracking_msgs',
                                                                               'srl_laser_features',
                                                                               'srl_laser_segmentation']),
                                                                  'description': 'Person detectors for laser range data',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'srl_laser_detectors',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'released'},
                                          'srl_laser_features': {'authors': ['Kai O. Arras',
                                                                             'Matthias Luber',
                                                                             'Timm Linder'],
                                                                 'deps': set(['catkin',
                                                                              'eigen_conversions',
                                                                              'roscpp',
                                                                              'roslib']),
                                                                 'description': "Features that can be calculated on segments of laser range data, based upon the features described in Matthias Luber's PhD thesis",
                                                                 'license': 'BSD',
                                                                 'maintainers': ['Timm Linder'],
                                                                 'name': 'srl_laser_features',
                                                                 'repository': 'spencer_people_tracking',
                                                                 'status': 'released'},
                                          'srl_laser_segmentation': {'authors': ['Matthias Luber',
                                                                                 'Timm Linder'],
                                                                     'deps': set(['catkin',
                                                                                  'eigen_conversions',
                                                                                  'message_generation',
                                                                                  'message_runtime',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'sensor_msgs',
                                                                                  'spencer_tracking_msgs',
                                                                                  'std_msgs',
                                                                                  'visualization_msgs']),
                                                                     'description': 'Messages and algorithms + ROS nodes for segmentation and annotation of laserscans',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'srl_laser_segmentation',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'released'},
                                          'srl_nearest_neighbor_tracker': {'authors': ['Timm Linder',
                                                                                       'Fabian Girrbach'],
                                                                           'deps': set(['angles',
                                                                                        'catkin',
                                                                                        'cmake_modules',
                                                                                        'eigen_conversions',
                                                                                        'roslib',
                                                                                        'spencer_diagnostics',
                                                                                        'spencer_tracking_msgs',
                                                                                        'srl_laser_segmentation',
                                                                                        'tf',
                                                                                        'tf_conversions']),
                                                                           'description': 'Nearest-neighbor person tracker',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'srl_nearest_neighbor_tracker',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'released'},
                                          'srl_tracking_exporter': {'authors': ['Timm Linder'],
                                                                    'deps': set(['catkin',
                                                                                 'eigen_conversions',
                                                                                 'message_generation',
                                                                                 'roslib',
                                                                                 'rospy',
                                                                                 'spencer_tracking_msgs',
                                                                                 'tf',
                                                                                 'tf_conversions']),
                                                                    'description': 'Various exporters e.g. for SVG renderings',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'srl_tracking_exporter',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'released'},
                                          'srl_tracking_logfile_import': {'authors': ['Timm Linder'],
                                                                          'deps': set(['catkin',
                                                                                       'roslib',
                                                                                       'rospy',
                                                                                       'srl_laser_segmentation',
                                                                                       'tf']),
                                                                          'description': 'Imports old CARMEN logfiles containing laser scans and annotations, and allows to publish them as ROS topics',
                                                                          'license': 'BSD',
                                                                          'maintainers': ['Timm Linder'],
                                                                          'name': 'srl_tracking_logfile_import',
                                                                          'repository': 'spencer_people_tracking',
                                                                          'status': 'released'},
                                          'track_annotation_tool': {'authors': ['Timm Linder'],
                                                                    'deps': set(['catkin',
                                                                                 'roslib',
                                                                                 'rqt_gui',
                                                                                 'rqt_gui_py',
                                                                                 'rviz',
                                                                                 'spencer_human_attribute_msgs',
                                                                                 'spencer_tracking_msgs']),
                                                                    'description': 'Standalone tool and supplementary RViz plugin for annotating person tracks',
                                                                    'license': 'BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'track_annotation_tool',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'released'},
                                          'video_to_bagfile': {'authors': '',
                                                               'deps': set(['catkin',
                                                                            'cv_bridge',
                                                                            'image_transport',
                                                                            'rosbag',
                                                                            'roscpp',
                                                                            'roslib',
                                                                            'rospy']),
                                                               'description': 'Converts video files (e.g. *.mov, *.avi) into ROS bagfiles.',
                                                               'license': 'BSD',
                                                               'maintainers': ['Timm Linder'],
                                                               'name': 'video_to_bagfile',
                                                               'repository': 'spencer_people_tracking',
                                                               'status': 'released'}},
                             'required_by_repositories': set(['iliad_human_perception',
                                                              'iliad_smu_package',
                                                              'lcas_iliad_experiments',
                                                              'rgbd_gpu_detector']),
                             'requires_repositories': set([]),
                             'status': 'released',
                             'type': 'git',
                             'url': 'https://github.com/LCAS/spencer_people_tracking.git',
                             'version': 'master'},
 'spqrel_navigation': {'external_dependencies': set(['catkin',
                                                     'cv_bridge',
                                                     'dynamic_reconfigure',
                                                     'geometry_msgs',
                                                     'message_generation',
                                                     'move_base_msgs',
                                                     'nav_msgs',
                                                     'roscpp',
                                                     'sensor_msgs',
                                                     'tf']),
                       'internal_dependencies': set([]),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spqrel_navigation__ubuntu_xenial_amd64/',
                       'packages': {'spqrel_navigation': {'authors': ['Luca Iocchi',
                                                                      'Giorgio Grisetti',
                                                                      'Mayte Lazaro'],
                                                          'deps': set(['catkin',
                                                                       'cv_bridge',
                                                                       'dynamic_reconfigure',
                                                                       'geometry_msgs',
                                                                       'message_generation',
                                                                       'move_base_msgs',
                                                                       'nav_msgs',
                                                                       'roscpp',
                                                                       'sensor_msgs',
                                                                       'tf']),
                                                          'description': 'The spqrel_navigation package',
                                                          'license': 'MIT',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'spqrel_navigation',
                                                          'repository': 'spqrel_navigation',
                                                          'status': 'released'}},
                       'required_by_repositories': set([]),
                       'requires_repositories': set([]),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://github.com/LCAS/spqrel_navigation.git',
                       'version': 'master'},
 'steering_functions': {'external_dependencies': set(['catkin',
                                                      'cmake_modules',
                                                      'costmap_2d',
                                                      'geometry_msgs',
                                                      'nav_msgs',
                                                      'roscpp',
                                                      'roslib',
                                                      'tf',
                                                      'visualization_msgs']),
                        'internal_dependencies': set([]),
                        'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__steering_functions__ubuntu_xenial_amd64/',
                        'packages': {'steering_functions': {'authors': ['Holger Banzhaf'],
                                                            'deps': set(['catkin',
                                                                         'cmake_modules',
                                                                         'costmap_2d',
                                                                         'geometry_msgs',
                                                                         'nav_msgs',
                                                                         'roscpp',
                                                                         'roslib',
                                                                         'tf',
                                                                         'visualization_msgs']),
                                                            'description': 'The steering_functions package',
                                                            'license': 'Apache-2.0',
                                                            'maintainers': ['Marc Hanheide'],
                                                            'name': 'steering_functions',
                                                            'repository': 'steering_functions',
                                                            'status': 'released'}},
                        'required_by_repositories': set(['iliad_smp']),
                        'requires_repositories': set([]),
                        'status': 'released',
                        'type': 'git',
                        'url': 'https://github.com/iliad-project/steering_functions.git',
                        'version': 'iliad'},
 'strands_apps': {'external_dependencies': set(['actionlib',
                                                'actionlib_msgs',
                                                'catkin',
                                                'dynamic_reconfigure',
                                                'geometry_msgs',
                                                'message_generation',
                                                'message_runtime',
                                                'move_base_msgs',
                                                'nav_msgs',
                                                'roscpp',
                                                'rosnode',
                                                'rospy',
                                                'rostopic',
                                                'sensor_msgs',
                                                'std_msgs',
                                                'tf']),
                  'internal_dependencies': set(['mary_tts',
                                                'mongodb_store',
                                                'robot_talk']),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_apps__ubuntu_xenial_amd64/',
                  'packages': {'door_pass': {'authors': '',
                                             'deps': set(['actionlib',
                                                          'actionlib_msgs',
                                                          'catkin',
                                                          'geometry_msgs',
                                                          'mary_tts',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'mongodb_store',
                                                          'move_base_msgs',
                                                          'nav_msgs',
                                                          'robot_talk',
                                                          'roscpp',
                                                          'rospy',
                                                          'sensor_msgs',
                                                          'std_msgs',
                                                          'tf']),
                                             'description': 'Used to navigate through narrow doors',
                                             'license': 'MIT',
                                             'maintainers': ['gestom',
                                                             'Bruno Lacerda',
                                                             'Nick Hawes'],
                                             'name': 'door_pass',
                                             'repository': 'strands_apps',
                                             'status': 'released'},
                               'marathon_reporter': {'authors': '',
                                                     'deps': set(['catkin',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'mongodb_store',
                                                                  'nav_msgs',
                                                                  'rospy',
                                                                  'std_msgs']),
                                                     'description': 'The marathon_reporter package sends mileage and runtime statistics to the STRANDS Robot Marathon server.',
                                                     'license': 'GPL',
                                                     'maintainers': ['Chris Burbridge'],
                                                     'name': 'marathon_reporter',
                                                     'repository': 'strands_apps',
                                                     'status': 'released'},
                               'odometry_mileage': {'authors': ['Christian Dondrup'],
                                                    'deps': set(['catkin',
                                                                 'geometry_msgs',
                                                                 'mongodb_store',
                                                                 'nav_msgs',
                                                                 'roscpp',
                                                                 'std_msgs']),
                                                    'description': 'The odometry_mileage package',
                                                    'license': 'MIT',
                                                    'maintainers': ['Christian Dondrup'],
                                                    'name': 'odometry_mileage',
                                                    'repository': 'strands_apps',
                                                    'status': 'released'},
                               'pose_extractor': {'authors': ['Christian Dondrup'],
                                                  'deps': set(['catkin',
                                                               'geometry_msgs',
                                                               'nav_msgs',
                                                               'rospy']),
                                                  'description': 'The pose_extractor package',
                                                  'license': 'MIT',
                                                  'maintainers': ['Christian Dondrup'],
                                                  'name': 'pose_extractor',
                                                  'repository': 'strands_apps',
                                                  'status': 'released'},
                               'ramp_climb': {'authors': ['gestom'],
                                              'deps': set(['actionlib',
                                                           'actionlib_msgs',
                                                           'catkin',
                                                           'geometry_msgs',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'move_base_msgs',
                                                           'roscpp',
                                                           'rospy',
                                                           'sensor_msgs',
                                                           'std_msgs',
                                                           'tf']),
                                              'description': 'Used to navigate through narrow corridors',
                                              'license': 'MIT',
                                              'maintainers': ['gestom'],
                                              'name': 'ramp_climb',
                                              'repository': 'strands_apps',
                                              'status': 'released'},
                               'reconfigure_inflation': {'authors': ['Nils Bore'],
                                                         'deps': set(['actionlib',
                                                                      'actionlib_msgs',
                                                                      'catkin',
                                                                      'dynamic_reconfigure',
                                                                      'move_base_msgs',
                                                                      'rospy']),
                                                         'description': 'The reconfigure inflation package',
                                                         'license': 'BSD',
                                                         'maintainers': ['Nils Bore'],
                                                         'name': 'reconfigure_inflation',
                                                         'repository': 'strands_apps',
                                                         'status': 'released'},
                               'roslaunch_axserver': {'authors': ['Marc Hanheide'],
                                                      'deps': set(['actionlib',
                                                                   'actionlib_msgs',
                                                                   'catkin',
                                                                   'message_generation',
                                                                   'message_runtime',
                                                                   'rospy']),
                                                      'description': 'launch other ROS launch files via an actionlib interface',
                                                      'license': 'MIT',
                                                      'maintainers': ['Marc Hanheide'],
                                                      'name': 'roslaunch_axserver',
                                                      'repository': 'strands_apps',
                                                      'status': 'released'},
                               'state_checker': {'authors': ['Rares Ambrus'],
                                                 'deps': set(['catkin',
                                                              'geometry_msgs',
                                                              'nav_msgs',
                                                              'roscpp',
                                                              'rospy',
                                                              'std_msgs']),
                                                 'description': 'The state_checker package',
                                                 'license': 'MIT',
                                                 'maintainers': ['Rares Ambrus'],
                                                 'name': 'state_checker',
                                                 'repository': 'strands_apps',
                                                 'status': 'released'},
                               'static_transform_manager': {'authors': ['Chris Burbridge'],
                                                            'deps': set(['catkin',
                                                                         'geometry_msgs',
                                                                         'message_generation',
                                                                         'rospy',
                                                                         'std_msgs',
                                                                         'tf']),
                                                            'description': 'The static_transform_manager package provides a node providing services to set static transformations, similar to starting a tf/static_transform_publisher node.',
                                                            'license': 'BSD',
                                                            'maintainers': ['Chris Burbridge'],
                                                            'name': 'static_transform_manager',
                                                            'repository': 'strands_apps',
                                                            'status': 'released'},
                               'strands_apps': {'authors': ['Christian Dondrup'],
                                                'deps': set(['catkin',
                                                             'door_pass',
                                                             'marathon_reporter',
                                                             'odometry_mileage',
                                                             'pose_extractor',
                                                             'ramp_climb',
                                                             'reconfigure_inflation',
                                                             'roslaunch_axserver',
                                                             'state_checker',
                                                             'strands_emails',
                                                             'topic_republisher']),
                                                'description': 'The strands_apps metapackage',
                                                'license': 'MIT',
                                                'maintainers': ['Christian Dondrup'],
                                                'name': 'strands_apps',
                                                'repository': 'strands_apps',
                                                'status': 'released'},
                               'strands_emails': {'authors': '',
                                                  'deps': set(['actionlib',
                                                               'actionlib_msgs',
                                                               'catkin',
                                                               'message_generation',
                                                               'roscpp',
                                                               'rospy']),
                                                  'description': 'The strands_emails package',
                                                  'license': 'MIT',
                                                  'maintainers': ['Jaime Pulido Fentanes'],
                                                  'name': 'strands_emails',
                                                  'repository': 'strands_apps',
                                                  'status': 'released'},
                               'topic_republisher': {'authors': '',
                                                     'deps': set(['catkin',
                                                                  'geometry_msgs',
                                                                  'rospy',
                                                                  'sensor_msgs']),
                                                     'description': 'The topic_republisher package',
                                                     'license': 'BSD',
                                                     'maintainers': ['Nick Hawes'],
                                                     'name': 'topic_republisher',
                                                     'repository': 'strands_apps',
                                                     'status': 'released'},
                               'topological_roslaunch': {'authors': ['Nick Hawes'],
                                                         'deps': set(['actionlib',
                                                                      'actionlib_msgs',
                                                                      'catkin',
                                                                      'roslaunch_axserver',
                                                                      'rospy',
                                                                      'std_msgs']),
                                                         'description': 'A package to trigger roslaunch_axserver at topological nodes.',
                                                         'license': 'MIT',
                                                         'maintainers': ['Nick Hawes'],
                                                         'name': 'topological_roslaunch',
                                                         'repository': 'strands_apps',
                                                         'status': 'released'},
                               'watchdog_node': {'authors': ['Chris Burbridge'],
                                                 'deps': set(['catkin',
                                                              'rosnode',
                                                              'rospy',
                                                              'rostopic']),
                                                 'description': 'The watchdog_node package provides configurable watchdogs that trigger configurable actions.',
                                                 'license': 'BSD',
                                                 'maintainers': ['Chris Burbridge'],
                                                 'name': 'watchdog_node',
                                                 'repository': 'strands_apps',
                                                 'status': 'released'}},
                  'required_by_repositories': set(['strands_executive',
                                                   'strands_hri',
                                                   'strands_morse',
                                                   'strands_navigation']),
                  'requires_repositories': set(['mongodb_store',
                                                'strands_ui']),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/strands-project/strands_apps.git',
                  'version': 'kinetic-devel'},
 'strands_executive': {'external_dependencies': set(['actionlib',
                                                     'actionlib_msgs',
                                                     'catkin',
                                                     'geometry_msgs',
                                                     'message_generation',
                                                     'message_runtime',
                                                     'roscpp',
                                                     'rosgraph_msgs',
                                                     'rospy',
                                                     'rostest',
                                                     'std_msgs',
                                                     'std_srvs']),
                       'internal_dependencies': set(['door_pass',
                                                     'mdp_plan_exec',
                                                     'mongodb_store',
                                                     'mongodb_store_msgs',
                                                     'prism_strands',
                                                     'scheduler',
                                                     'scipoptsuite',
                                                     'strands_executive_msgs',
                                                     'strands_navigation_msgs',
                                                     'topological_navigation',
                                                     'topological_utils',
                                                     'wait_action']),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive__ubuntu_xenial_amd64/',
                       'packages': {'gcal_routine': {'authors': '',
                                                     'deps': set(['catkin',
                                                                  'message_generation',
                                                                  'mongodb_store_msgs',
                                                                  'rospy',
                                                                  'rostest',
                                                                  'std_msgs',
                                                                  'strands_executive_msgs']),
                                                     'description': 'The gcal_routine package',
                                                     'license': 'MIT',
                                                     'maintainers': ['Marc Hanheide'],
                                                     'name': 'gcal_routine',
                                                     'repository': 'strands_executive',
                                                     'status': 'released'},
                                    'mdp_plan_exec': {'authors': '',
                                                      'deps': set(['actionlib',
                                                                   'actionlib_msgs',
                                                                   'catkin',
                                                                   'door_pass',
                                                                   'prism_strands',
                                                                   'rospy',
                                                                   'std_msgs',
                                                                   'strands_executive_msgs',
                                                                   'strands_navigation_msgs',
                                                                   'topological_navigation']),
                                                      'description': 'The mdp_plan_exec package',
                                                      'license': 'MIT',
                                                      'maintainers': ['Bruno Lacerda'],
                                                      'name': 'mdp_plan_exec',
                                                      'repository': 'strands_executive',
                                                      'status': 'released'},
                                    'prism_strands': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'roscpp']),
                                                      'description': 'The PRISM model checker adapted for use in the STRANDS system. Note you require Java 8 to be set as your default runtime to use this pacakge.',
                                                      'license': 'GPL',
                                                      'maintainers': ['Bruno Lacerda',
                                                                      'Nick Hawes'],
                                                      'name': 'prism_strands',
                                                      'repository': 'strands_executive',
                                                      'status': 'released'},
                                    'scheduler': {'authors': ['Lenka Mudrova'],
                                                  'deps': set(['catkin',
                                                               'mongodb_store',
                                                               'roscpp',
                                                               'rospy',
                                                               'scipoptsuite',
                                                               'strands_executive_msgs']),
                                                  'description': 'A task scheduler implemented using mixed integer programming.',
                                                  'license': 'MIT',
                                                  'maintainers': ['Nick Hawes',
                                                                  'Lenka Mudrova'],
                                                  'name': 'scheduler',
                                                  'repository': 'strands_executive',
                                                  'status': 'released'},
                                    'scipoptsuite': {'authors': '',
                                                     'deps': set(['catkin']),
                                                     'description': 'This installs version 3.0.2 of SCIP optimisation suite.',
                                                     'license': 'ZIB Academic License',
                                                     'maintainers': ['Nick Hawes'],
                                                     'name': 'scipoptsuite',
                                                     'repository': 'strands_executive',
                                                     'status': 'released'},
                                    'sim_clock': {'authors': ['Nick Hawes'],
                                                  'deps': set(['catkin',
                                                               'rosgraph_msgs',
                                                               'rospy']),
                                                  'description': 'A package to run rostime at a configurable rate.',
                                                  'license': 'MIT',
                                                  'maintainers': ['Nick Hawes'],
                                                  'name': 'sim_clock',
                                                  'repository': 'strands_executive',
                                                  'status': 'released'},
                                    'strands_executive_msgs': {'authors': ['Nick Hawes'],
                                                               'deps': set(['actionlib',
                                                                            'actionlib_msgs',
                                                                            'catkin',
                                                                            'geometry_msgs',
                                                                            'message_generation',
                                                                            'message_runtime',
                                                                            'mongodb_store_msgs',
                                                                            'rospy',
                                                                            'std_msgs']),
                                                               'description': 'Messages used to interact with the STRANDS executive framework.',
                                                               'license': 'MIT',
                                                               'maintainers': ['Nick Hawes'],
                                                               'name': 'strands_executive_msgs',
                                                               'repository': 'strands_executive',
                                                               'status': 'released'},
                                    'task_executor': {'authors': ['Nick Hawes'],
                                                      'deps': set(['actionlib',
                                                                   'actionlib_msgs',
                                                                   'catkin',
                                                                   'geometry_msgs',
                                                                   'mdp_plan_exec',
                                                                   'message_generation',
                                                                   'message_runtime',
                                                                   'mongodb_store',
                                                                   'mongodb_store_msgs',
                                                                   'rospy',
                                                                   'rostest',
                                                                   'scheduler',
                                                                   'strands_executive_msgs',
                                                                   'topological_navigation',
                                                                   'topological_utils',
                                                                   'wait_action']),
                                                      'description': 'A package for triggering and monitoring the execution of actionlib-based tasks.',
                                                      'license': 'MIT',
                                                      'maintainers': ['Nick Hawes'],
                                                      'name': 'task_executor',
                                                      'repository': 'strands_executive',
                                                      'status': 'released'},
                                    'wait_action': {'authors': ['Jane Doe'],
                                                    'deps': set(['actionlib',
                                                                 'actionlib_msgs',
                                                                 'catkin',
                                                                 'message_generation',
                                                                 'message_runtime',
                                                                 'rospy',
                                                                 'std_srvs',
                                                                 'strands_executive_msgs']),
                                                    'description': 'The wait_action package implements an action to wait for a configurable length of time, or until woken.',
                                                    'license': 'MIT',
                                                    'maintainers': ['nah'],
                                                    'name': 'wait_action',
                                                    'repository': 'strands_executive',
                                                    'status': 'released'}},
                       'required_by_repositories': set(['iliad_execution',
                                                        'lindimp',
                                                        'rasberry',
                                                        'strands_executive_behaviours']),
                       'requires_repositories': set(['mongodb_store',
                                                     'strands_apps',
                                                     'strands_navigation']),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://github.com/strands-project/strands_executive.git',
                       'version': 'kinetic-devel'},
 'strands_executive_behaviours': {'external_dependencies': set(['dynamic_reconfigure',
                                                                'std_msgs',
                                                                'std_srvs']),
                                  'internal_dependencies': set(['mongodb_store',
                                                                'scitos_msgs',
                                                                'strands_executive_msgs',
                                                                'strands_navigation_msgs',
                                                                'task_executor']),
                                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive_behaviours__ubuntu_xenial_amd64/',
                                  'packages': {'automated_routine': {'authors': [],
                                                                     'deps': set([]),
                                                                     'description': u'This package provides a way of automatically populating a routine with tasks based on a definition specified using a yaml file.',
                                                                     'license': 'MIT',
                                                                     'maintainers': ['Michal Staniaszek'],
                                                                     'name': 'automated_routine',
                                                                     'repository': 'strands_executive_behaviours',
                                                                     'status': 'source'},
                                               'routine_behaviours': {'authors': ['Nick Hawes'],
                                                                      'deps': set(['dynamic_reconfigure',
                                                                                   'mongodb_store',
                                                                                   'scitos_msgs',
                                                                                   'std_msgs',
                                                                                   'std_srvs',
                                                                                   'strands_executive_msgs',
                                                                                   'strands_navigation_msgs',
                                                                                   'task_executor']),
                                                                      'description': u'Code to generate routine robot behaviours, including repsonses to idle and low charge situations.',
                                                                      'license': 'MIT',
                                                                      'maintainers': ['Nick Hawes'],
                                                                      'name': 'routine_behaviours',
                                                                      'repository': 'strands_executive_behaviours',
                                                                      'status': 'source'}},
                                  'required_by_repositories': set([]),
                                  'requires_repositories': set(['mongodb_store',
                                                                'scitos_common',
                                                                'strands_executive',
                                                                'strands_navigation']),
                                  'status': 'source',
                                  'type': 'git',
                                  'url': 'https://github.com/strands-project/strands_executive_behaviours.git',
                                  'version': 'hydro-devel'},
 'strands_hri': {'external_dependencies': set(['actionlib',
                                               'actionlib_msgs',
                                               'catkin',
                                               'dwa_local_planner',
                                               'dynamic_reconfigure',
                                               'geometry_msgs',
                                               'message_filters',
                                               'message_generation',
                                               'message_runtime',
                                               'move_base_msgs',
                                               'nav_msgs',
                                               'roscpp',
                                               'roslib',
                                               'rospy',
                                               'rostest',
                                               'rosunit',
                                               'sensor_msgs',
                                               'std_msgs',
                                               'std_srvs',
                                               'tf']),
                 'internal_dependencies': set(['bayes_people_tracker',
                                               'flir_pantilt_d46',
                                               'hrsi_representation',
                                               'hrsi_state_prediction',
                                               'hrsi_velocity_costmaps',
                                               'mary_tts',
                                               'mongodb_store',
                                               'nav_goals_generator',
                                               'pose_extractor',
                                               'qsr_lib',
                                               'qsr_prob_rep',
                                               'scitos_ptu',
                                               'smach',
                                               'smach_ros',
                                               'strands_gazing',
                                               'strands_human_aware_navigation',
                                               'strands_navigation_msgs']),
                 'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_hri__ubuntu_xenial_amd64/',
                 'packages': {'han_action_dispatcher': {'authors': ['Christian Dondrup'],
                                                        'deps': set(['actionlib',
                                                                     'actionlib_msgs',
                                                                     'catkin',
                                                                     'dynamic_reconfigure',
                                                                     'move_base_msgs',
                                                                     'rospy',
                                                                     'std_msgs',
                                                                     'strands_human_aware_navigation']),
                                                        'description': 'The han_action_dispatcher package',
                                                        'license': 'MIT',
                                                        'maintainers': ['Christian Dondrup'],
                                                        'name': 'han_action_dispatcher',
                                                        'repository': 'strands_hri',
                                                        'status': 'released'},
                              'hrsi_launch': {'authors': ['Christian Dondrup'],
                                              'deps': set(['catkin',
                                                           'hrsi_representation',
                                                           'hrsi_state_prediction',
                                                           'hrsi_velocity_costmaps',
                                                           'qsr_lib',
                                                           'qsr_prob_rep']),
                                              'description': 'The hrsi_launch package',
                                              'license': 'MIT',
                                              'maintainers': ['Christian Dondrup'],
                                              'name': 'hrsi_launch',
                                              'repository': 'strands_hri',
                                              'status': 'released'},
                              'hrsi_representation': {'authors': ['Christian Dondrup'],
                                                      'deps': set(['bayes_people_tracker',
                                                                   'catkin',
                                                                   'dynamic_reconfigure',
                                                                   'geometry_msgs',
                                                                   'message_generation',
                                                                   'nav_msgs',
                                                                   'qsr_lib',
                                                                   'roslib',
                                                                   'rospy',
                                                                   'rostest',
                                                                   'rosunit',
                                                                   'sensor_msgs',
                                                                   'std_msgs']),
                                                      'description': 'The hrsi_representation package',
                                                      'license': 'MIT',
                                                      'maintainers': ['Christian Dondrup'],
                                                      'name': 'hrsi_representation',
                                                      'repository': 'strands_hri',
                                                      'status': 'released'},
                              'hrsi_state_prediction': {'authors': ['Christian Dondrup'],
                                                        'deps': set(['catkin',
                                                                     'hrsi_representation',
                                                                     'message_generation',
                                                                     'message_runtime',
                                                                     'qsr_prob_rep',
                                                                     'rospy',
                                                                     'std_msgs']),
                                                        'description': 'The hrsi_state_prediction package',
                                                        'license': 'MIT',
                                                        'maintainers': ['Christian Dondrup'],
                                                        'name': 'hrsi_state_prediction',
                                                        'repository': 'strands_hri',
                                                        'status': 'released'},
                              'hrsi_velocity_costmaps': {'authors': ['Christian Dondrup'],
                                                         'deps': set(['bayes_people_tracker',
                                                                      'catkin',
                                                                      'dynamic_reconfigure',
                                                                      'geometry_msgs',
                                                                      'hrsi_representation',
                                                                      'hrsi_state_prediction',
                                                                      'message_filters',
                                                                      'nav_msgs',
                                                                      'rospy']),
                                                         'description': 'The hrsi_velocity_costmap package',
                                                         'license': 'MIT',
                                                         'maintainers': ['Christian Dondrup'],
                                                         'name': 'hrsi_velocity_costmaps',
                                                         'repository': 'strands_hri',
                                                         'status': 'released'},
                              'strands_gazing': {'authors': ['Christian Dondrup'],
                                                 'deps': set(['actionlib',
                                                              'actionlib_msgs',
                                                              'catkin',
                                                              'geometry_msgs',
                                                              'message_generation',
                                                              'message_runtime',
                                                              'roscpp',
                                                              'sensor_msgs',
                                                              'std_msgs',
                                                              'tf']),
                                                 'description': 'The strands_gazing package',
                                                 'license': 'MIT',
                                                 'maintainers': ['Christian Dondrup'],
                                                 'name': 'strands_gazing',
                                                 'repository': 'strands_hri',
                                                 'status': 'released'},
                              'strands_hri': {'authors': ['Christian Dondrup'],
                                              'deps': set(['catkin',
                                                           'strands_gazing',
                                                           'strands_hri_launch',
                                                           'strands_human_aware_navigation',
                                                           'strands_human_following',
                                                           'strands_interaction_behaviours',
                                                           'strands_simple_follow_me',
                                                           'strands_visualise_speech']),
                                              'description': 'The strands_hri metapackage',
                                              'license': 'MIT',
                                              'maintainers': ['Christian Dondrup'],
                                              'name': 'strands_hri',
                                              'repository': 'strands_hri',
                                              'status': 'released'},
                              'strands_hri_launch': {'authors': ['Christian Dondrup'],
                                                     'deps': set(['catkin',
                                                                  'pose_extractor',
                                                                  'strands_gazing',
                                                                  'strands_human_aware_navigation']),
                                                     'description': 'The strands_hri_launch package',
                                                     'license': 'MIT',
                                                     'maintainers': ['Christian Dondrup'],
                                                     'name': 'strands_hri_launch',
                                                     'repository': 'strands_hri',
                                                     'status': 'released'},
                              'strands_human_aware_navigation': {'authors': ['Christian Dondrup'],
                                                                 'deps': set(['actionlib',
                                                                              'actionlib_msgs',
                                                                              'bayes_people_tracker',
                                                                              'catkin',
                                                                              'dwa_local_planner',
                                                                              'dynamic_reconfigure',
                                                                              'geometry_msgs',
                                                                              'message_filters',
                                                                              'move_base_msgs',
                                                                              'roscpp',
                                                                              'rospy',
                                                                              'strands_gazing']),
                                                                 'description': 'The strands_human_aware_velocity package',
                                                                 'license': 'MIT',
                                                                 'maintainers': ['Christian Dondrup'],
                                                                 'name': 'strands_human_aware_navigation',
                                                                 'repository': 'strands_hri',
                                                                 'status': 'released'},
                              'strands_human_following': {'authors': ['Ferdian Jovan'],
                                                          'deps': set(['actionlib',
                                                                       'actionlib_msgs',
                                                                       'bayes_people_tracker',
                                                                       'catkin',
                                                                       'geometry_msgs',
                                                                       'message_generation',
                                                                       'nav_goals_generator',
                                                                       'rospy',
                                                                       'scitos_ptu',
                                                                       'sensor_msgs',
                                                                       'smach',
                                                                       'smach_ros',
                                                                       'std_msgs',
                                                                       'strands_navigation_msgs',
                                                                       'tf']),
                                                          'description': 'The strands_human_following package',
                                                          'license': 'MIT',
                                                          'maintainers': ['Ferdian Jovan'],
                                                          'name': 'strands_human_following',
                                                          'repository': 'strands_hri',
                                                          'status': 'released'},
                              'strands_interaction_behaviours': {'authors': ['Christian Dondrup'],
                                                                 'deps': set(['actionlib',
                                                                              'actionlib_msgs',
                                                                              'catkin',
                                                                              'flir_pantilt_d46',
                                                                              'geometry_msgs',
                                                                              'mary_tts',
                                                                              'message_generation',
                                                                              'message_runtime',
                                                                              'mongodb_store',
                                                                              'roscpp',
                                                                              'rospy',
                                                                              'std_msgs',
                                                                              'std_srvs',
                                                                              'strands_gazing']),
                                                                 'description': 'The strands_interaction_behaviours package',
                                                                 'license': 'MIT',
                                                                 'maintainers': ['Christian Dondrup'],
                                                                 'name': 'strands_interaction_behaviours',
                                                                 'repository': 'strands_hri',
                                                                 'status': 'released'},
                              'strands_simple_follow_me': {'authors': ['Christian Dondrup'],
                                                           'deps': set(['actionlib',
                                                                        'bayes_people_tracker',
                                                                        'catkin',
                                                                        'geometry_msgs',
                                                                        'move_base_msgs',
                                                                        'roscpp',
                                                                        'tf']),
                                                           'description': 'The strands_simple_follow_me package',
                                                           'license': 'MIT',
                                                           'maintainers': ['Christian Dondrup'],
                                                           'name': 'strands_simple_follow_me',
                                                           'repository': 'strands_hri',
                                                           'status': 'released'},
                              'strands_visualise_speech': {'authors': ['Christian Dondrup'],
                                                           'deps': set(['actionlib',
                                                                        'actionlib_msgs',
                                                                        'catkin',
                                                                        'mary_tts',
                                                                        'message_generation',
                                                                        'message_runtime',
                                                                        'roscpp',
                                                                        'rospy',
                                                                        'std_msgs']),
                                                           'description': 'The strands_visualise_speech package',
                                                           'license': 'LGPL',
                                                           'maintainers': ['Christian Dondrup'],
                                                           'name': 'strands_visualise_speech',
                                                           'repository': 'strands_hri',
                                                           'status': 'released'}},
                 'required_by_repositories': set(['lindimp']),
                 'requires_repositories': set(['executive_smach_strands',
                                               'mongodb_store',
                                               'scitos_apps',
                                               'scitos_drivers',
                                               'strands_apps',
                                               'strands_navigation',
                                               'strands_perception_people',
                                               'strands_qsr_lib',
                                               'strands_ui']),
                 'status': 'released',
                 'type': 'git',
                 'url': 'https://github.com/strands-project/strands_hri.git',
                 'version': 'kinetic-devel'},
 'strands_morse': {'external_dependencies': set(['catkin',
                                                 'cv_bridge',
                                                 'message_filters',
                                                 'pcl_ros',
                                                 'roscpp',
                                                 'rospy',
                                                 'sensor_msgs',
                                                 'std_msgs',
                                                 'tf']),
                   'internal_dependencies': set(['openni_wrapper',
                                                 'scitos_description',
                                                 'scitos_msgs',
                                                 'scitos_ptu',
                                                 'strands_movebase',
                                                 'topic_republisher']),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_morse__ubuntu_xenial_amd64/',
                   'packages': {'strands_morse': {'authors': ['Lars Kunze',
                                                              'Chris Burbridge'],
                                                  'deps': set(['catkin',
                                                               'cv_bridge',
                                                               'message_filters',
                                                               'openni_wrapper',
                                                               'pcl_ros',
                                                               'roscpp',
                                                               'rospy',
                                                               'scitos_description',
                                                               'scitos_msgs',
                                                               'scitos_ptu',
                                                               'sensor_msgs',
                                                               'std_msgs',
                                                               'strands_movebase',
                                                               'tf',
                                                               'topic_republisher']),
                                                  'description': 'The strands_morse package',
                                                  'license': 'BSD',
                                                  'maintainers': ['Marc Hanheide',
                                                                  'Lars Kunze',
                                                                  'Chris Burbridge'],
                                                  'name': 'strands_morse',
                                                  'repository': 'strands_morse',
                                                  'status': 'released'}},
                   'required_by_repositories': set(['strands_navigation']),
                   'requires_repositories': set(['openni_wrapper',
                                                 'scitos_apps',
                                                 'scitos_common',
                                                 'strands_apps',
                                                 'strands_movebase']),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/strands-project/strands_morse.git',
                   'version': 'kinetic-devel'},
 'strands_movebase': {'external_dependencies': set(['actionlib',
                                                    'actionlib_msgs',
                                                    'amcl',
                                                    'catkin',
                                                    'cmake_modules',
                                                    'costmap_2d',
                                                    'cv_bridge',
                                                    'dwa_local_planner',
                                                    'dynamic_reconfigure',
                                                    'geometry_msgs',
                                                    'map_server',
                                                    'message_runtime',
                                                    'nav_core',
                                                    'nav_msgs',
                                                    'navfn',
                                                    'nodelet',
                                                    'pcl_conversions',
                                                    'pcl_ros',
                                                    'pluginlib',
                                                    'rosconsole',
                                                    'roscpp',
                                                    'rospy',
                                                    'sensor_msgs',
                                                    'std_msgs',
                                                    'tf',
                                                    'visualization_msgs']),
                      'internal_dependencies': set(['mongodb_store']),
                      'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_movebase__ubuntu_xenial_amd64/',
                      'packages': {'calibrate_chest': {'authors': ['Nils Bore'],
                                                       'deps': set(['actionlib',
                                                                    'actionlib_msgs',
                                                                    'catkin',
                                                                    'mongodb_store',
                                                                    'pcl_ros',
                                                                    'roscpp',
                                                                    'sensor_msgs',
                                                                    'std_msgs']),
                                                       'description': 'This package contains one node that calculates the angle and height between the camera publishing on topic /chest_xtion and the floor. This data is saved in the mongodb_store and published by another node when starting the robot with the scitos_bringup launch file.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Nils Bore'],
                                                       'name': 'calibrate_chest',
                                                       'repository': 'strands_movebase',
                                                       'status': 'released'},
                                   'movebase_state_service': {'authors': ['Nils Bore',
                                                                          'Bruno Lacerda'],
                                                              'deps': set(['catkin',
                                                                           'costmap_2d',
                                                                           'cv_bridge',
                                                                           'geometry_msgs',
                                                                           'message_runtime',
                                                                           'nav_core',
                                                                           'nav_msgs',
                                                                           'navfn',
                                                                           'roscpp',
                                                                           'sensor_msgs',
                                                                           'std_msgs',
                                                                           'tf']),
                                                              'description': 'This service returns the local and global costmaps as image with the global and local plans overlaid. It also returns the last image from the camera.',
                                                              'license': 'BSD',
                                                              'maintainers': ['nbore'],
                                                              'name': 'movebase_state_service',
                                                              'repository': 'strands_movebase',
                                                              'status': 'released'},
                                   'param_loader': {'authors': '',
                                                    'deps': set(['catkin',
                                                                 'dynamic_reconfigure',
                                                                 'rospy']),
                                                    'description': 'The param_loader package',
                                                    'license': 'MIT',
                                                    'maintainers': ['Bruno Lacerda'],
                                                    'name': 'param_loader',
                                                    'repository': 'strands_movebase',
                                                    'status': 'released'},
                                   'strands_description': {'authors': ['Nils Bore'],
                                                           'deps': set(['calibrate_chest',
                                                                        'catkin']),
                                                           'description': 'The strands_description package contains the description of the optional chest camera of the STRANDS robot.',
                                                           'license': 'MIT',
                                                           'maintainers': ['Nils Bore'],
                                                           'name': 'strands_description',
                                                           'repository': 'strands_movebase',
                                                           'status': 'released'},
                                   'strands_movebase': {'authors': ['Nils Bore',
                                                                    'Bruno Lacerda'],
                                                        'deps': set(['amcl',
                                                                     'catkin',
                                                                     'dwa_local_planner',
                                                                     'map_server',
                                                                     'movebase_state_service',
                                                                     'nodelet',
                                                                     'pcl_ros',
                                                                     'roscpp',
                                                                     'sensor_msgs',
                                                                     'std_msgs',
                                                                     'strands_description',
                                                                     'strands_navfn',
                                                                     'tf']),
                                                        'description': 'This package contains components for using the ROS move base together with the Scitos G5 robot. There is options for running obstacle avoidance both with only laser and with an additional depth-sensing camera mounted in front. The additional nodes in the package are for processing the incoming clouds from the camera for obstacle avoidance.',
                                                        'license': 'MIT',
                                                        'maintainers': ['nbore'],
                                                        'name': 'strands_movebase',
                                                        'repository': 'strands_movebase',
                                                        'status': 'released'},
                                   'strands_navfn': {'authors': ['Kurt Konolige',
                                                                 'Eitan Marder-Eppstein',
                                                                 'contradict@gmail.com'],
                                                     'deps': set(['catkin',
                                                                  'cmake_modules',
                                                                  'costmap_2d',
                                                                  'geometry_msgs',
                                                                  'nav_core',
                                                                  'nav_msgs',
                                                                  'pcl_conversions',
                                                                  'pcl_ros',
                                                                  'pluginlib',
                                                                  'rosconsole',
                                                                  'roscpp',
                                                                  'tf',
                                                                  'visualization_msgs']),
                                                     'description': "This package is a copy of the navfn package, with a small edit to allow for setting of the goal_tolerance param at runtime. The navfn package is currently maintained by David V. Lu!! davidvlu@gmail.com and Michael Ferguson mferguson@fetchrobotics.com navfn provides a fast interpolated navigation function that can be used to create plans for a mobile base. The planner assumes a circular robot and operates on a costmap to find a minimum cost plan from a start point to an end point in a grid. The navigation function is computed with Dijkstra's algorithm, but support for an A* heuristic may also be added in the near future. navfn also provides a ROS wrapper for the navfn planner that adheres to the nav_core::BaseGlobalPlanner interface specified in",
                                                     'license': 'BSD',
                                                     'maintainers': ['Bruno Lacerda'],
                                                     'name': 'strands_navfn',
                                                     'repository': 'strands_movebase',
                                                     'status': 'released'}},
                      'required_by_repositories': set(['strands_morse',
                                                       'strands_navigation']),
                      'requires_repositories': set(['mongodb_store']),
                      'status': 'released',
                      'type': 'git',
                      'url': 'https://github.com/strands-project/strands_movebase.git',
                      'version': 'indigo-devel'},
 'strands_navigation': {'external_dependencies': set(['actionlib',
                                                      'actionlib_msgs',
                                                      'catkin',
                                                      'dwa_local_planner',
                                                      'geometry_msgs',
                                                      'gmapping',
                                                      'message_generation',
                                                      'message_runtime',
                                                      'move_base',
                                                      'move_base_msgs',
                                                      'nav_msgs',
                                                      'roscpp',
                                                      'roslib',
                                                      'rosparam',
                                                      'rospy',
                                                      'rostest',
                                                      'rosunit',
                                                      'rviz',
                                                      'sensor_msgs',
                                                      'std_msgs',
                                                      'std_srvs',
                                                      'tf',
                                                      'visualization_msgs']),
                        'internal_dependencies': set(['fremenserver',
                                                      'mongodb_store',
                                                      'monitored_navigation',
                                                      'movebase_state_service',
                                                      'scitos_teleop',
                                                      'smach',
                                                      'smach_ros',
                                                      'strands_emails',
                                                      'strands_morse',
                                                      'strands_navigation_msgs',
                                                      'topological_navigation']),
                        'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_navigation__ubuntu_xenial_amd64/',
                        'packages': {'emergency_behaviours': {'authors': ['Jaime Pulido Fentanes'],
                                                              'deps': set(['actionlib_msgs',
                                                                           'catkin',
                                                                           'mongodb_store',
                                                                           'nav_msgs',
                                                                           'rospy',
                                                                           'sensor_msgs',
                                                                           'std_msgs',
                                                                           'strands_emails',
                                                                           'topological_navigation']),
                                                              'description': 'The emergency_behaviours package',
                                                              'license': 'MIT',
                                                              'maintainers': ['Jaime Pulido Fentanes'],
                                                              'name': 'emergency_behaviours',
                                                              'repository': 'strands_navigation',
                                                              'status': 'released'},
                                     'joy_map_saver': {'authors': ['Christian Dondrup',
                                                                   'Jaime Pulido Fentanes'],
                                                       'deps': set(['catkin',
                                                                    'gmapping',
                                                                    'roscpp',
                                                                    'rospy',
                                                                    'sensor_msgs',
                                                                    'std_msgs']),
                                                       'description': 'The map_saver package',
                                                       'license': 'MIT',
                                                       'maintainers': ['Jaime Pulido Fentanes',
                                                                       'Christian Dondrup'],
                                                       'name': 'joy_map_saver',
                                                       'repository': 'strands_navigation',
                                                       'status': 'released'},
                                     'monitored_navigation': {'authors': '',
                                                              'deps': set(['actionlib',
                                                                           'actionlib_msgs',
                                                                           'catkin',
                                                                           'geometry_msgs',
                                                                           'mongodb_store',
                                                                           'move_base_msgs',
                                                                           'movebase_state_service',
                                                                           'rospy',
                                                                           'smach',
                                                                           'smach_ros',
                                                                           'std_msgs',
                                                                           'std_srvs',
                                                                           'strands_navigation_msgs']),
                                                              'description': 'The monitored_navigation package',
                                                              'license': 'MIT',
                                                              'maintainers': ['Bruno Lacerda'],
                                                              'name': 'monitored_navigation',
                                                              'repository': 'strands_navigation',
                                                              'status': 'released'},
                                     'nav_goals_generator': {'authors': ['Lars Kunze'],
                                                             'deps': set(['catkin',
                                                                          'geometry_msgs',
                                                                          'message_generation',
                                                                          'nav_msgs',
                                                                          'rospy',
                                                                          'std_msgs',
                                                                          'tf',
                                                                          'visualization_msgs']),
                                                             'description': 'The nav_goals_generator package',
                                                             'license': 'MIT',
                                                             'maintainers': ['Lars Kunze'],
                                                             'name': 'nav_goals_generator',
                                                             'repository': 'strands_navigation',
                                                             'status': 'released'},
                                     'pose_initialiser': {'authors': ['Jaime Pulido Fentanes'],
                                                          'deps': set(['catkin',
                                                                       'geometry_msgs',
                                                                       'message_runtime',
                                                                       'rospy']),
                                                          'description': 'The pose_initialiser package',
                                                          'license': 'MIT',
                                                          'maintainers': ['Jaime Pulido Fentanes'],
                                                          'name': 'pose_initialiser',
                                                          'repository': 'strands_navigation',
                                                          'status': 'released'},
                                     'strands_navigation': {'authors': '',
                                                            'deps': set(['catkin',
                                                                         'emergency_behaviours',
                                                                         'joy_map_saver',
                                                                         'monitored_navigation',
                                                                         'nav_goals_generator',
                                                                         'strands_navigation_msgs',
                                                                         'topological_logging_manager',
                                                                         'topological_navigation',
                                                                         'topological_utils']),
                                                            'description': 'The strands_navigation package',
                                                            'license': 'MIT',
                                                            'maintainers': ['Bruno Lacerda'],
                                                            'name': 'strands_navigation',
                                                            'repository': 'strands_navigation',
                                                            'status': 'released'},
                                     'strands_navigation_msgs': {'authors': ['Bruno Lacerda'],
                                                                 'deps': set(['actionlib',
                                                                              'actionlib_msgs',
                                                                              'catkin',
                                                                              'geometry_msgs',
                                                                              'message_generation',
                                                                              'sensor_msgs',
                                                                              'std_msgs']),
                                                                 'description': 'The strands_navigation_msgs package',
                                                                 'license': 'MIT',
                                                                 'maintainers': ['Bruno Lacerda'],
                                                                 'name': 'strands_navigation_msgs',
                                                                 'repository': 'strands_navigation',
                                                                 'status': 'released'},
                                     'topological_logging_manager': {'authors': '',
                                                                     'deps': set(['catkin',
                                                                                  'message_generation',
                                                                                  'message_runtime',
                                                                                  'rosparam',
                                                                                  'rospy',
                                                                                  'std_msgs',
                                                                                  'strands_navigation_msgs']),
                                                                     'description': 'The topological_logging_manager package',
                                                                     'license': 'MIT',
                                                                     'maintainers': ['cdondrup'],
                                                                     'name': 'topological_logging_manager',
                                                                     'repository': 'strands_navigation',
                                                                     'status': 'released'},
                                     'topological_navigation': {'authors': ['Jaime Pulido Fentanes'],
                                                                'deps': set(['actionlib',
                                                                             'actionlib_msgs',
                                                                             'catkin',
                                                                             'dwa_local_planner',
                                                                             'fremenserver',
                                                                             'geometry_msgs',
                                                                             'message_generation',
                                                                             'message_runtime',
                                                                             'mongodb_store',
                                                                             'monitored_navigation',
                                                                             'move_base',
                                                                             'nav_msgs',
                                                                             'roslib',
                                                                             'rospy',
                                                                             'rostest',
                                                                             'rosunit',
                                                                             'scitos_teleop',
                                                                             'sensor_msgs',
                                                                             'std_msgs',
                                                                             'std_srvs',
                                                                             'strands_morse',
                                                                             'strands_navigation_msgs',
                                                                             'tf',
                                                                             'visualization_msgs']),
                                                                'description': 'The topological_navigation package',
                                                                'license': 'MIT',
                                                                'maintainers': ['Jaime Pulido Fentanes'],
                                                                'name': 'topological_navigation',
                                                                'repository': 'strands_navigation',
                                                                'status': 'released'},
                                     'topological_rviz_tools': {'authors': ['Michal Staniaszek'],
                                                                'deps': set(['catkin',
                                                                             'geometry_msgs',
                                                                             'message_generation',
                                                                             'message_runtime',
                                                                             'roscpp',
                                                                             'rviz',
                                                                             'std_msgs',
                                                                             'strands_navigation_msgs']),
                                                                'description': 'Topological map construction for strands',
                                                                'license': 'BSD',
                                                                'maintainers': ['Michal Staniaszek'],
                                                                'name': 'topological_rviz_tools',
                                                                'repository': 'strands_navigation',
                                                                'status': 'released'},
                                     'topological_utils': {'authors': ['Jaime Pulido Fentanes',
                                                                       'gpdas'],
                                                           'deps': set(['catkin',
                                                                        'geometry_msgs',
                                                                        'message_generation',
                                                                        'message_runtime',
                                                                        'mongodb_store',
                                                                        'rospy',
                                                                        'strands_navigation_msgs',
                                                                        'topological_navigation',
                                                                        'visualization_msgs']),
                                                           'description': 'The topological_utils package',
                                                           'license': 'MIT',
                                                           'maintainers': ['Jaime Pulido Fentanes'],
                                                           'name': 'topological_utils',
                                                           'repository': 'strands_navigation',
                                                           'status': 'released'}},
                        'required_by_repositories': set(['iliad_execution',
                                                         'lindimp',
                                                         'rasberry',
                                                         'strands_executive',
                                                         'strands_executive_behaviours',
                                                         'strands_hri',
                                                         'strands_perception_people',
                                                         'strands_recovery_behaviours',
                                                         'uol_cmp9767m']),
                        'requires_repositories': set(['executive_smach_strands',
                                                      'fremen',
                                                      'mongodb_store',
                                                      'scitos_apps',
                                                      'strands_apps',
                                                      'strands_morse',
                                                      'strands_movebase']),
                        'status': 'released',
                        'type': 'git',
                        'url': 'https://github.com/strands-project/strands_navigation.git',
                        'version': 'indigo-devel'},
 'strands_perception_people': {'external_dependencies': set(['catkin',
                                                             'cmake_modules',
                                                             'cv_bridge',
                                                             'eigen_conversions',
                                                             'genpy',
                                                             'geometry_msgs',
                                                             'image_transport',
                                                             'laser_filters',
                                                             'map_laser',
                                                             'message_filters',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'nav_msgs',
                                                             'rosbag_migration_rule',
                                                             'roscpp',
                                                             'roslib',
                                                             'rospy',
                                                             'rostopic',
                                                             'sensor_msgs',
                                                             'std_msgs',
                                                             'tf',
                                                             'tf_conversions',
                                                             'visualization_msgs']),
                               'internal_dependencies': set(['bayes_people_tracker',
                                                             'bayes_people_tracker_logging',
                                                             'bayes_tracking',
                                                             'detector_msg_to_pose_array',
                                                             'ground_plane_estimation',
                                                             'leg_detector',
                                                             'mdl_people_tracker',
                                                             'mongodb_store',
                                                             'odometry_to_motion_matrix',
                                                             'people_msgs',
                                                             'people_tracker_filter',
                                                             'strands_navigation_msgs',
                                                             'topological_logging_manager',
                                                             'upper_body_detector']),
                               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_perception_people__ubuntu_xenial_amd64/',
                               'packages': {'bayes_people_tracker': {'authors': ['Christian Dondrup'],
                                                                     'deps': set(['bayes_tracking',
                                                                                  'catkin',
                                                                                  'geometry_msgs',
                                                                                  'message_generation',
                                                                                  'message_runtime',
                                                                                  'people_msgs',
                                                                                  'rosbag_migration_rule',
                                                                                  'roscpp',
                                                                                  'std_msgs',
                                                                                  'tf',
                                                                                  'visualization_msgs']),
                                                                     'description': 'The bayes_people_tracker package',
                                                                     'license': 'MIT',
                                                                     'maintainers': ['Marc Hanheide'],
                                                                     'name': 'bayes_people_tracker',
                                                                     'repository': 'strands_perception_people',
                                                                     'status': 'released'},
                                            'bayes_people_tracker_logging': {'authors': ['Christian Dondrup'],
                                                                             'deps': set(['bayes_people_tracker',
                                                                                          'catkin',
                                                                                          'geometry_msgs',
                                                                                          'mdl_people_tracker',
                                                                                          'message_filters',
                                                                                          'message_generation',
                                                                                          'message_runtime',
                                                                                          'mongodb_store',
                                                                                          'rospy',
                                                                                          'tf',
                                                                                          'upper_body_detector']),
                                                                             'description': 'The bayes_people_tracker_logging package',
                                                                             'license': 'MIT',
                                                                             'maintainers': ['Marc Hanheide'],
                                                                             'name': 'bayes_people_tracker_logging',
                                                                             'repository': 'strands_perception_people',
                                                                             'status': 'released'},
                                            'detector_msg_to_pose_array': {'authors': ['Christian Dondrup'],
                                                                           'deps': set(['catkin',
                                                                                        'genpy',
                                                                                        'geometry_msgs',
                                                                                        'roslib',
                                                                                        'rospy',
                                                                                        'rostopic']),
                                                                           'description': 'The detector_msg_to_pose_array package',
                                                                           'license': 'MIT',
                                                                           'maintainers': ['Marc Hanheide'],
                                                                           'name': 'detector_msg_to_pose_array',
                                                                           'repository': 'strands_perception_people',
                                                                           'status': 'released'},
                                            'ground_plane_estimation': {'authors': ['Dennis Mitzel',
                                                                                    'Christian Dondrup'],
                                                                        'deps': set(['catkin',
                                                                                     'cv_bridge',
                                                                                     'image_transport',
                                                                                     'message_filters',
                                                                                     'message_generation',
                                                                                     'message_runtime',
                                                                                     'roscpp',
                                                                                     'sensor_msgs',
                                                                                     'std_msgs',
                                                                                     'tf']),
                                                                        'description': 'The ground_plane_estimation package',
                                                                        'license': 'BSD',
                                                                        'maintainers': ['Marc Hanheide'],
                                                                        'name': 'ground_plane_estimation',
                                                                        'repository': 'strands_perception_people',
                                                                        'status': 'released'},
                                            'human_trajectory': {'authors': ['Ferdian Jovan'],
                                                                 'deps': set(['bayes_people_tracker',
                                                                              'catkin',
                                                                              'geometry_msgs',
                                                                              'message_filters',
                                                                              'message_generation',
                                                                              'message_runtime',
                                                                              'mongodb_store',
                                                                              'rospy',
                                                                              'std_msgs',
                                                                              'strands_navigation_msgs',
                                                                              'tf',
                                                                              'topological_logging_manager']),
                                                                 'description': 'A package that stitch human poses together to create a trajectory for the human',
                                                                 'license': 'MIT',
                                                                 'maintainers': ['Ferdian Jovan'],
                                                                 'name': 'human_trajectory',
                                                                 'repository': 'strands_perception_people',
                                                                 'status': 'released'},
                                            'mdl_people_tracker': {'authors': ['Dennis Mitzel',
                                                                               'Christian Dondrup'],
                                                                   'deps': set(['catkin',
                                                                                'cv_bridge',
                                                                                'geometry_msgs',
                                                                                'ground_plane_estimation',
                                                                                'image_transport',
                                                                                'message_filters',
                                                                                'message_generation',
                                                                                'message_runtime',
                                                                                'roscpp',
                                                                                'sensor_msgs',
                                                                                'std_msgs',
                                                                                'tf',
                                                                                'upper_body_detector',
                                                                                'visual_odometry',
                                                                                'visualization_msgs']),
                                                                   'description': 'The mdl_people_tracker package',
                                                                   'license': 'BSD',
                                                                   'maintainers': ['Marc Hanheide'],
                                                                   'name': 'mdl_people_tracker',
                                                                   'repository': 'strands_perception_people',
                                                                   'status': 'released'},
                                            'odometry_to_motion_matrix': {'authors': ['Christian Dondrup'],
                                                                          'deps': set(['catkin',
                                                                                       'cmake_modules',
                                                                                       'eigen_conversions',
                                                                                       'nav_msgs',
                                                                                       'roscpp',
                                                                                       'tf',
                                                                                       'tf_conversions',
                                                                                       'visual_odometry']),
                                                                          'description': 'The odometry_to_motion_matrix package',
                                                                          'license': 'MIT',
                                                                          'maintainers': ['Marc Hanheide'],
                                                                          'name': 'odometry_to_motion_matrix',
                                                                          'repository': 'strands_perception_people',
                                                                          'status': 'released'},
                                            'people_tracker_emulator': {'authors': ['Christian Dondrup'],
                                                                        'deps': set(['bayes_people_tracker',
                                                                                     'catkin',
                                                                                     'geometry_msgs',
                                                                                     'people_msgs',
                                                                                     'rospy',
                                                                                     'std_msgs',
                                                                                     'tf',
                                                                                     'visualization_msgs']),
                                                                        'description': 'The people_tracker_emulator package',
                                                                        'license': 'MIT',
                                                                        'maintainers': ['Marc Hanheide'],
                                                                        'name': 'people_tracker_emulator',
                                                                        'repository': 'strands_perception_people',
                                                                        'status': 'released'},
                                            'people_tracker_filter': {'authors': ['Christian Dondrup'],
                                                                      'deps': set(['bayes_people_tracker',
                                                                                   'catkin',
                                                                                   'geometry_msgs',
                                                                                   'message_filters',
                                                                                   'nav_msgs',
                                                                                   'people_msgs',
                                                                                   'roscpp',
                                                                                   'std_msgs',
                                                                                   'tf',
                                                                                   'visualization_msgs']),
                                                                      'description': 'The people_tracker_filter package',
                                                                      'license': 'MIT',
                                                                      'maintainers': ['Marc Hanheide'],
                                                                      'name': 'people_tracker_filter',
                                                                      'repository': 'strands_perception_people',
                                                                      'status': 'released'},
                                            'perception_people_launch': {'authors': ['Christian Dondrup',
                                                                                     'Dennis Mitzel'],
                                                                         'deps': set(['bayes_people_tracker',
                                                                                      'bayes_people_tracker_logging',
                                                                                      'catkin',
                                                                                      'detector_msg_to_pose_array',
                                                                                      'ground_plane_estimation',
                                                                                      'laser_filters',
                                                                                      'leg_detector',
                                                                                      'map_laser',
                                                                                      'mdl_people_tracker',
                                                                                      'odometry_to_motion_matrix',
                                                                                      'people_msgs',
                                                                                      'people_tracker_filter',
                                                                                      'upper_body_detector']),
                                                                         'description': 'The perception_people_launch package',
                                                                         'license': 'MIT',
                                                                         'maintainers': ['Marc Hanheide'],
                                                                         'name': 'perception_people_launch',
                                                                         'repository': 'strands_perception_people',
                                                                         'status': 'released'},
                                            'rwth_upper_body_skeleton_random_walk': {'authors': '',
                                                                                     'deps': set(['catkin',
                                                                                                  'cv_bridge',
                                                                                                  'image_transport',
                                                                                                  'message_filters',
                                                                                                  'message_generation',
                                                                                                  'message_runtime',
                                                                                                  'roscpp',
                                                                                                  'sensor_msgs',
                                                                                                  'std_msgs',
                                                                                                  'upper_body_detector']),
                                                                                     'description': 'The upper_body_skeleton package',
                                                                                     'license': 'MIT',
                                                                                     'maintainers': ['Umer Rafi'],
                                                                                     'name': 'rwth_upper_body_skeleton_random_walk',
                                                                                     'repository': 'strands_perception_people',
                                                                                     'status': 'released'},
                                            'strands_perception_people': {'authors': ['Christian Dondrup'],
                                                                          'deps': set(['bayes_people_tracker',
                                                                                       'bayes_people_tracker_logging',
                                                                                       'catkin',
                                                                                       'ground_plane_estimation',
                                                                                       'human_trajectory',
                                                                                       'mdl_people_tracker',
                                                                                       'odometry_to_motion_matrix',
                                                                                       'people_tracker_emulator',
                                                                                       'people_tracker_filter',
                                                                                       'perception_people_launch',
                                                                                       'upper_body_detector',
                                                                                       'vision_people_logging',
                                                                                       'visual_odometry']),
                                                                          'description': 'The strands_perception_people metapackage',
                                                                          'license': 'MIT',
                                                                          'maintainers': ['Marc Hanheide'],
                                                                          'name': 'strands_perception_people',
                                                                          'repository': 'strands_perception_people',
                                                                          'status': 'released'},
                                            'upper_body_detector': {'authors': ['Christian Dondrup',
                                                                                'Dennis Mitzel'],
                                                                    'deps': set(['catkin',
                                                                                 'cv_bridge',
                                                                                 'geometry_msgs',
                                                                                 'ground_plane_estimation',
                                                                                 'image_transport',
                                                                                 'message_filters',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'roscpp',
                                                                                 'sensor_msgs',
                                                                                 'std_msgs',
                                                                                 'visualization_msgs']),
                                                                    'description': 'The upper_body_detector package',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Marc Hanheide'],
                                                                    'name': 'upper_body_detector',
                                                                    'repository': 'strands_perception_people',
                                                                    'status': 'released'},
                                            'vision_people_logging': {'authors': ['Lucas Beyer'],
                                                                      'deps': set(['catkin',
                                                                                   'geometry_msgs',
                                                                                   'message_filters',
                                                                                   'message_generation',
                                                                                   'message_runtime',
                                                                                   'mongodb_store',
                                                                                   'rospy',
                                                                                   'sensor_msgs',
                                                                                   'tf',
                                                                                   'upper_body_detector']),
                                                                      'description': 'The vision_people_logging package',
                                                                      'license': 'MIT',
                                                                      'maintainers': ['Lucas Beyer'],
                                                                      'name': 'vision_people_logging',
                                                                      'repository': 'strands_perception_people',
                                                                      'status': 'released'},
                                            'visual_odometry': {'authors': ['Christian Dondrup',
                                                                            'Dennis Mitzel'],
                                                                'deps': set(['catkin',
                                                                             'cmake_modules',
                                                                             'cv_bridge',
                                                                             'geometry_msgs',
                                                                             'image_transport',
                                                                             'message_filters',
                                                                             'message_generation',
                                                                             'message_runtime',
                                                                             'roscpp',
                                                                             'sensor_msgs',
                                                                             'std_msgs']),
                                                                'description': 'The visual_odometry package',
                                                                'license': 'GPL-3',
                                                                'maintainers': ['Marc Hanheide'],
                                                                'name': 'visual_odometry',
                                                                'repository': 'strands_perception_people',
                                                                'status': 'released'}},
                               'required_by_repositories': set(['lcas_iliad_experiments',
                                                                'rasberry',
                                                                'strands_hri']),
                               'requires_repositories': set(['bayes_tracking',
                                                             'mongodb_store',
                                                             'people_detection',
                                                             'strands_navigation']),
                               'status': 'released',
                               'type': 'git',
                               'url': 'https://github.com/strands-project/strands_perception_people.git',
                               'version': 'kinetic-devel'},
 'strands_qsr_lib': {'external_dependencies': set(['catkin',
                                                   'message_generation',
                                                   'message_runtime',
                                                   'roslib',
                                                   'rospy',
                                                   'rostest',
                                                   'rosunit',
                                                   'std_msgs',
                                                   'std_srvs']),
                     'internal_dependencies': set([]),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_qsr_lib__ubuntu_xenial_amd64/',
                     'packages': {'qsr_lib': {'authors': '',
                                              'deps': set(['catkin',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'roslib',
                                                           'rospy',
                                                           'rostest',
                                                           'rosunit',
                                                           'std_msgs']),
                                              'description': 'The qsr_lib package',
                                              'license': 'MIT',
                                              'maintainers': ['Yiannis Gatsoulis',
                                                              'Marc Hanheide'],
                                              'name': 'qsr_lib',
                                              'repository': 'strands_qsr_lib',
                                              'status': 'released'},
                                  'qsr_prob_rep': {'authors': ['Christian Dondrup'],
                                                   'deps': set(['catkin',
                                                                'message_generation',
                                                                'message_runtime',
                                                                'roslib',
                                                                'rospy',
                                                                'rostest',
                                                                'rosunit',
                                                                'std_msgs',
                                                                'std_srvs']),
                                                   'description': 'The qsr_prob_rep package',
                                                   'license': 'GPLv2',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'qsr_prob_rep',
                                                   'repository': 'strands_qsr_lib',
                                                   'status': 'released'},
                                  'strands_qsr_lib': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'qsr_lib',
                                                                   'qsr_prob_rep']),
                                                      'description': 'The strands_qsr_lib metapackage',
                                                      'license': 'MIT',
                                                      'maintainers': ['Yiannis Gatsoulis',
                                                                      'Marc Hanheide'],
                                                      'name': 'strands_qsr_lib',
                                                      'repository': 'strands_qsr_lib',
                                                      'status': 'released'}},
                     'required_by_repositories': set(['lcas_iliad_experiments',
                                                      'strands_hri']),
                     'requires_repositories': set([]),
                     'status': 'released',
                     'type': 'git',
                     'url': 'https://github.com/strands-project/strands_qsr_lib.git',
                     'version': 'master'},
 'strands_recovery_behaviours': {'external_dependencies': set(['actionlib',
                                                               'actionlib_msgs',
                                                               'catkin',
                                                               'cmake_modules',
                                                               'dynamic_reconfigure',
                                                               'geometry_msgs',
                                                               'message_generation',
                                                               'message_runtime',
                                                               'move_base_msgs',
                                                               'pcl_ros',
                                                               'roscpp',
                                                               'rospy',
                                                               'sensor_msgs',
                                                               'std_msgs',
                                                               'std_srvs',
                                                               'tf']),
                                 'internal_dependencies': set(['backtrack_behaviour',
                                                               'mary_tts',
                                                               'mongodb_media_server',
                                                               'monitored_navigation',
                                                               'pygame_managed_player',
                                                               'scitos_msgs',
                                                               'scitos_ptu',
                                                               'smach',
                                                               'smach_ros',
                                                               'sound_player_server',
                                                               'strands_human_help',
                                                               'strands_monitored_nav_states',
                                                               'strands_navigation_msgs',
                                                               'strands_tweets',
                                                               'strands_webserver',
                                                               'walking_group_recovery']),
                                 'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_recovery_behaviours__ubuntu_xenial_amd64/',
                                 'packages': {'backoff_behaviour': {'authors': ['Tom Krajnik'],
                                                                    'deps': set(['actionlib',
                                                                                 'actionlib_msgs',
                                                                                 'catkin',
                                                                                 'geometry_msgs',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'move_base_msgs',
                                                                                 'roscpp',
                                                                                 'rospy',
                                                                                 'sensor_msgs',
                                                                                 'std_msgs',
                                                                                 'tf']),
                                                                    'description': 'Recovery behaviour that allows to aleviate mover_base mistakes.',
                                                                    'license': 'MIT',
                                                                    'maintainers': ['gestom'],
                                                                    'name': 'backoff_behaviour',
                                                                    'repository': 'strands_recovery_behaviours',
                                                                    'status': 'released'},
                                              'backtrack_behaviour': {'authors': '',
                                                                      'deps': set(['actionlib',
                                                                                   'actionlib_msgs',
                                                                                   'catkin',
                                                                                   'cmake_modules',
                                                                                   'dynamic_reconfigure',
                                                                                   'geometry_msgs',
                                                                                   'mary_tts',
                                                                                   'message_generation',
                                                                                   'message_runtime',
                                                                                   'move_base_msgs',
                                                                                   'pcl_ros',
                                                                                   'roscpp',
                                                                                   'rospy',
                                                                                   'scitos_msgs',
                                                                                   'scitos_ptu',
                                                                                   'sensor_msgs',
                                                                                   'std_msgs',
                                                                                   'std_srvs']),
                                                                      'description': 'The backtrack_behaviour package',
                                                                      'license': 'MIT',
                                                                      'maintainers': ['Nils Bore'],
                                                                      'name': 'backtrack_behaviour',
                                                                      'repository': 'strands_recovery_behaviours',
                                                                      'status': 'released'},
                                              'strands_human_help': {'authors': '',
                                                                     'deps': set(['actionlib',
                                                                                  'catkin',
                                                                                  'mary_tts',
                                                                                  'monitored_navigation',
                                                                                  'rospy',
                                                                                  'strands_tweets',
                                                                                  'strands_webserver']),
                                                                     'description': 'The strands_human_help package',
                                                                     'license': 'MIT',
                                                                     'maintainers': ['Bruno Lacerda'],
                                                                     'name': 'strands_human_help',
                                                                     'repository': 'strands_recovery_behaviours',
                                                                     'status': 'released'},
                                              'strands_monitored_nav_states': {'authors': '',
                                                                               'deps': set(['actionlib',
                                                                                            'actionlib_msgs',
                                                                                            'backtrack_behaviour',
                                                                                            'catkin',
                                                                                            'mary_tts',
                                                                                            'monitored_navigation',
                                                                                            'move_base_msgs',
                                                                                            'rospy',
                                                                                            'scitos_msgs',
                                                                                            'sensor_msgs',
                                                                                            'smach',
                                                                                            'smach_ros',
                                                                                            'std_msgs',
                                                                                            'strands_navigation_msgs']),
                                                                               'description': 'The strands_monitored_nav_states package',
                                                                               'license': 'MIT',
                                                                               'maintainers': ['Bruno Lacerda'],
                                                                               'name': 'strands_monitored_nav_states',
                                                                               'repository': 'strands_recovery_behaviours',
                                                                               'status': 'released'},
                                              'strands_recovery_behaviours': {'authors': ['Bruno Lacerda'],
                                                                              'deps': set(['backtrack_behaviour',
                                                                                           'catkin',
                                                                                           'monitored_navigation',
                                                                                           'strands_human_help',
                                                                                           'strands_monitored_nav_states',
                                                                                           'walking_group_recovery']),
                                                                              'description': 'The strands_recovery_behaviours',
                                                                              'license': 'MIT',
                                                                              'maintainers': ['Bruno Lacerda'],
                                                                              'name': 'strands_recovery_behaviours',
                                                                              'repository': 'strands_recovery_behaviours',
                                                                              'status': 'released'},
                                              'walking_group_recovery': {'authors': ['Nils Bore'],
                                                                         'deps': set(['actionlib',
                                                                                      'actionlib_msgs',
                                                                                      'catkin',
                                                                                      'mary_tts',
                                                                                      'mongodb_media_server',
                                                                                      'monitored_navigation',
                                                                                      'pygame_managed_player',
                                                                                      'rospy',
                                                                                      'smach',
                                                                                      'smach_ros',
                                                                                      'sound_player_server',
                                                                                      'std_msgs',
                                                                                      'strands_monitored_nav_states',
                                                                                      'strands_navigation_msgs']),
                                                                         'description': 'The AAF walking group monitored navigation recovery package',
                                                                         'license': 'BSD',
                                                                         'maintainers': ['Nils Bore'],
                                                                         'name': 'walking_group_recovery',
                                                                         'repository': 'strands_recovery_behaviours',
                                                                         'status': 'released'}},
                                 'required_by_repositories': set([]),
                                 'requires_repositories': set(['executive_smach_strands',
                                                               'scitos_apps',
                                                               'scitos_common',
                                                               'strands_navigation',
                                                               'strands_social',
                                                               'strands_ui']),
                                 'status': 'released',
                                 'type': 'git',
                                 'url': 'https://github.com/strands-project/strands_recovery_behaviours.git',
                                 'version': 'hydro-devel'},
 'strands_social': {'external_dependencies': set(['actionlib',
                                                  'actionlib_msgs',
                                                  'catkin',
                                                  'cv_bridge',
                                                  'dynamic_reconfigure',
                                                  'geometry_msgs',
                                                  'image_transport',
                                                  'message_generation',
                                                  'message_runtime',
                                                  'roscpp',
                                                  'rospy',
                                                  'sensor_msgs',
                                                  'sound_play',
                                                  'std_msgs',
                                                  'std_srvs']),
                    'internal_dependencies': set(['scitos_msgs']),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_social__ubuntu_xenial_amd64/',
                    'packages': {'card_image_tweet': {'authors': ['Jaime Pulido Fentanes'],
                                                      'deps': set(['actionlib',
                                                                   'catkin',
                                                                   'cv_bridge',
                                                                   'fake_camera_effects',
                                                                   'image_branding',
                                                                   'rospy',
                                                                   'sensor_msgs',
                                                                   'social_card_reader',
                                                                   'std_msgs',
                                                                   'strands_tweets']),
                                                      'description': 'The card_image_tweet package',
                                                      'license': 'MIT',
                                                      'maintainers': ['Jaime Pulido Fentanes'],
                                                      'name': 'card_image_tweet',
                                                      'repository': 'strands_social',
                                                      'status': 'released'},
                                 'fake_camera_effects': {'authors': ['Christian Dondrup'],
                                                         'deps': set(['actionlib',
                                                                      'actionlib_msgs',
                                                                      'catkin',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'rospy',
                                                                      'scitos_msgs',
                                                                      'sensor_msgs',
                                                                      'sound_play',
                                                                      'std_msgs']),
                                                         'description': 'The fake_camera_effects package',
                                                         'license': 'MIT',
                                                         'maintainers': ['Christian Dondrup'],
                                                         'name': 'fake_camera_effects',
                                                         'repository': 'strands_social',
                                                         'status': 'released'},
                                 'image_branding': {'authors': ['Jaime Pulido Fentanes'],
                                                    'deps': set(['actionlib',
                                                                 'actionlib_msgs',
                                                                 'catkin',
                                                                 'cv_bridge',
                                                                 'image_transport',
                                                                 'message_generation',
                                                                 'rospy',
                                                                 'sensor_msgs',
                                                                 'std_msgs']),
                                                    'description': 'The image_branding package',
                                                    'license': 'MIT',
                                                    'maintainers': ['Jaime Pulido Fentanes'],
                                                    'name': 'image_branding',
                                                    'repository': 'strands_social',
                                                    'status': 'released'},
                                 'social_card_reader': {'authors': ['Tom Krajnik'],
                                                        'deps': set(['catkin',
                                                                     'dynamic_reconfigure',
                                                                     'geometry_msgs',
                                                                     'image_transport',
                                                                     'roscpp',
                                                                     'std_msgs']),
                                                        'description': 'Can read a limited amount of commands from cards presented to its camera',
                                                        'license': 'MIT',
                                                        'maintainers': ['Tom Krajnik'],
                                                        'name': 'social_card_reader',
                                                        'repository': 'strands_social',
                                                        'status': 'released'},
                                 'strands_social': {'authors': ['Christian Dondrup'],
                                                    'deps': set(['catkin',
                                                                 'fake_camera_effects',
                                                                 'image_branding',
                                                                 'social_card_reader',
                                                                 'strands_tweets']),
                                                    'description': 'The strands_social metapackage',
                                                    'license': 'MIT',
                                                    'maintainers': ['Christian Dondrup'],
                                                    'name': 'strands_social',
                                                    'repository': 'strands_social',
                                                    'status': 'released'},
                                 'strands_tweets': {'authors': ['Jaime Pulido Fentanes'],
                                                    'deps': set(['actionlib',
                                                                 'actionlib_msgs',
                                                                 'catkin',
                                                                 'message_generation',
                                                                 'roscpp',
                                                                 'rospy',
                                                                 'sensor_msgs',
                                                                 'std_msgs',
                                                                 'std_srvs']),
                                                    'description': 'The strands_tweets package',
                                                    'license': 'MIT',
                                                    'maintainers': ['Jaime Pulido Fentanes'],
                                                    'name': 'strands_tweets',
                                                    'repository': 'strands_social',
                                                    'status': 'released'}},
                    'required_by_repositories': set(['strands_recovery_behaviours']),
                    'requires_repositories': set(['scitos_common']),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/strands-project/strands_social.git',
                    'version': 'hydro-devel'},
 'strands_ui': {'external_dependencies': set(['actionlib',
                                              'actionlib_msgs',
                                              'catkin',
                                              'message_generation',
                                              'message_runtime',
                                              'roslib',
                                              'rospy',
                                              'rostest',
                                              'std_msgs',
                                              'std_srvs',
                                              'tf2_web_republisher']),
                'internal_dependencies': set(['mary_tts',
                                              'mongodb_media_server',
                                              'mongodb_store',
                                              'music_player',
                                              'pygame_managed_player',
                                              'rosbridge_server',
                                              'sound_player_server',
                                              'strands_webserver',
                                              'strands_webtools',
                                              'twitter_bootstrap']),
                'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_ui__ubuntu_xenial_amd64/',
                'packages': {'mary_tts': {'authors': '',
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'catkin',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'pygame_managed_player',
                                                       'roslib',
                                                       'rospy',
                                                       'std_msgs']),
                                          'description': 'The mary-tts package',
                                          'license': 'MARY License',
                                          'maintainers': ['Marc Hanheide'],
                                          'name': 'mary_tts',
                                          'repository': 'strands_ui',
                                          'status': 'released'},
                             'mongodb_media_server': {'authors': '',
                                                      'deps': set(['catkin',
                                                                   'mongodb_store',
                                                                   'rospy']),
                                                      'description': 'The mongodb_media_server package provides a web based interface for storing and retrieving media files in a mongodb database.',
                                                      'license': 'MIT',
                                                      'maintainers': ['Chris Burbridge'],
                                                      'name': 'mongodb_media_server',
                                                      'repository': 'strands_ui',
                                                      'status': 'released'},
                             'music_player': {'authors': ['Nils Bore'],
                                              'deps': set(['actionlib',
                                                           'actionlib_msgs',
                                                           'catkin',
                                                           'mongodb_media_server',
                                                           'pygame_managed_player',
                                                           'rospy']),
                                              'description': 'The media player for AAF, working with general mp3 folders',
                                              'license': 'BSD',
                                              'maintainers': ['Nils Bore'],
                                              'name': 'music_player',
                                              'repository': 'strands_ui',
                                              'status': 'released'},
                             'pygame_managed_player': {'authors': ['Marc Hanheide'],
                                                       'deps': set(['catkin',
                                                                    'message_runtime',
                                                                    'rospy',
                                                                    'rostest',
                                                                    'std_msgs',
                                                                    'std_srvs']),
                                                       'description': 'This implements a pygame based player class that can (and should) be instantiated in any sound playing nodes (e.g. Mary, Music player of the walking group, sample playing for navigation feedback, etc.) It uses some negotiation between different instances of this class using a shared ROS topic and priorities to control the volume. E.g. speech output should be set to a high priority (1.0), ensuring that it always take preference over e.g. music (by assigning a music playing node a priority of 0.8). The volume is controlled by min_vol and max_vol, being floats between 0.0 (muted) and 1.0 (max volume). The player sets the volume to min_vol when another player with higher priority starts playing and sets it back to max_vol when that other component stops. Furthermore, the class wraps the strange pygame event handling into an event-driven framework, where programmers can register a stop_callback to be called whenever the playing ends. Also, optionally, play methods can be used blocking to wait for a tune to finish playing.',
                                                       'license': 'MIT',
                                                       'maintainers': ['Marc Hanheide'],
                                                       'name': 'pygame_managed_player',
                                                       'repository': 'strands_ui',
                                                       'status': 'released'},
                             'robot_talk': {'authors': '',
                                            'deps': set(['catkin',
                                                         'mary_tts',
                                                         'message_generation',
                                                         'mongodb_store',
                                                         'rospy']),
                                            'description': 'The robot_talk package',
                                            'license': 'BSD',
                                            'maintainers': ['Lars Kunze'],
                                            'name': 'robot_talk',
                                            'repository': 'strands_ui',
                                            'status': 'released'},
                             'sound_player_server': {'authors': ['Nils Bore'],
                                                     'deps': set(['catkin',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'mongodb_media_server',
                                                                  'pygame_managed_player',
                                                                  'rospy']),
                                                     'description': 'The media player for AAF, working with general mp3 folders',
                                                     'license': 'BSD',
                                                     'maintainers': ['Nils Bore'],
                                                     'name': 'sound_player_server',
                                                     'repository': 'strands_ui',
                                                     'status': 'released'},
                             'strands_ui': {'authors': ['Christian Dondrup'],
                                            'deps': set(['catkin',
                                                         'mary_tts',
                                                         'mongodb_media_server',
                                                         'music_player',
                                                         'pygame_managed_player',
                                                         'rosbridge_server',
                                                         'sound_player_server',
                                                         'strands_webserver',
                                                         'tf2_web_republisher']),
                                            'description': 'The strands_ui metapackage',
                                            'license': 'MIT',
                                            'maintainers': ['Christian Dondrup'],
                                            'name': 'strands_ui',
                                            'repository': 'strands_ui',
                                            'status': 'released'},
                             'strands_webserver': {'authors': ['Nick Hawes',
                                                               'Chris Burbridge'],
                                                   'deps': set(['actionlib',
                                                                'actionlib_msgs',
                                                                'catkin',
                                                                'rosbridge_server',
                                                                'rospy',
                                                                'std_msgs',
                                                                'std_srvs',
                                                                'strands_webtools',
                                                                'twitter_bootstrap']),
                                                   'description': 'A webserver which responds to ROS service calls to display content.',
                                                   'license': 'MIT',
                                                   'maintainers': ['Nick Hawes',
                                                                   'Chris Burbridge'],
                                                   'name': 'strands_webserver',
                                                   'repository': 'strands_ui',
                                                   'status': 'released'}},
                'required_by_repositories': set(['lindimp',
                                                 'strands_apps',
                                                 'strands_hri',
                                                 'strands_recovery_behaviours']),
                'requires_repositories': set(['mongodb_store',
                                              'rosbridge_suite_lcas',
                                              'strands_webtools',
                                              'twitter_bootstrap']),
                'status': 'released',
                'type': 'git',
                'url': 'https://github.com/strands-project/strands_ui.git',
                'version': 'hydro-devel'},
 'strands_webtools': {'external_dependencies': set(['catkin',
                                                    'robot_pose_publisher',
                                                    'rosauth',
                                                    'tf2_web_republisher',
                                                    'web_video_server']),
                      'internal_dependencies': set(['rosapi',
                                                    'rosbridge_library',
                                                    'rosbridge_server',
                                                    'scitos_description']),
                      'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_webtools__ubuntu_xenial_amd64/',
                      'packages': {'strands_webtools': {'authors': ['Lars Kunze',
                                                                    'Nick Hawes',
                                                                    'Marc Hanheide'],
                                                        'deps': set(['catkin',
                                                                     'robot_pose_publisher',
                                                                     'rosapi',
                                                                     'rosauth',
                                                                     'rosbridge_library',
                                                                     'rosbridge_server',
                                                                     'scitos_description',
                                                                     'tf2_web_republisher',
                                                                     'web_video_server']),
                                                        'description': 'Remote control our robots via a browser',
                                                        'license': 'BSD',
                                                        'maintainers': ['Lars Kunze'],
                                                        'name': 'strands_webtools',
                                                        'repository': 'strands_webtools',
                                                        'status': 'released'}},
                      'required_by_repositories': set(['lindimp',
                                                       'strands_ui']),
                      'requires_repositories': set(['rosbridge_suite_lcas',
                                                    'scitos_common']),
                      'status': 'released',
                      'type': 'git',
                      'url': 'https://github.com/strands-project/strands_webtools.git',
                      'version': 'kinetic-devel'},
 'tf_bag': {'external_dependencies': set(['catkin',
                                          'geometry_msgs',
                                          'rosbag',
                                          'std_msgs',
                                          'tf']),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tf_bag__ubuntu_xenial_amd64/',
            'packages': {'tf_bag': {'authors': ['Marco Esposito'],
                                    'deps': set(['catkin',
                                                 'geometry_msgs',
                                                 'rosbag',
                                                 'std_msgs',
                                                 'tf']),
                                    'description': 'Utilities to transparently use tf data recorded with rosbag',
                                    'license': 'LGPLv3',
                                    'maintainers': ['Manuel Fernandez-Carmona'],
                                    'name': 'tf_bag',
                                    'repository': 'tf_bag',
                                    'status': 'released'}},
            'required_by_repositories': set([]),
            'requires_repositories': set([]),
            'status': 'released',
            'type': 'git',
            'url': 'https://github.com/LCAS/tf_bag.git',
            'version': 'master'},
 'thin_navigation': {'external_dependencies': set(['catkin',
                                                   'cv_bridge',
                                                   'dynamic_reconfigure',
                                                   'geometry_msgs',
                                                   'message_filters',
                                                   'move_base_msgs',
                                                   'nav_msgs',
                                                   'roscpp',
                                                   'sensor_msgs',
                                                   'std_srvs',
                                                   'tf']),
                     'internal_dependencies': set([]),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thin_navigation__ubuntu_xenial_amd64/',
                     'packages': {'thin_navigation': {'authors': ['Giorgio Grisetti'],
                                                      'deps': set(['catkin',
                                                                   'cv_bridge',
                                                                   'dynamic_reconfigure',
                                                                   'geometry_msgs',
                                                                   'message_filters',
                                                                   'move_base_msgs',
                                                                   'nav_msgs',
                                                                   'roscpp',
                                                                   'sensor_msgs',
                                                                   'std_srvs',
                                                                   'tf']),
                                                      'description': 'The thin_navigation package',
                                                      'license': 'TODO',
                                                      'maintainers': ['Marc Hanheide'],
                                                      'name': 'thin_navigation',
                                                      'repository': 'thin_navigation',
                                                      'status': 'released'}},
                     'required_by_repositories': set([]),
                     'requires_repositories': set([]),
                     'status': 'released',
                     'type': 'git',
                     'url': 'https://bitbucket.org/mhanheide/thin_navigation.git',
                     'version': 'master'},
 'thorvald': {'external_dependencies': set(['actionlib_msgs',
                                            'amcl',
                                            'angles',
                                            'catkin',
                                            'cob_generic_can',
                                            'cob_utilities',
                                            'control_msgs',
                                            'controller_manager',
                                            'diagnostic_msgs',
                                            'dynamic_reconfigure',
                                            'fake_localization',
                                            'geometry_msgs',
                                            'joy',
                                            'libntcan',
                                            'libpcan',
                                            'map_server',
                                            'message_generation',
                                            'message_runtime',
                                            'move_base',
                                            'nav_msgs',
                                            'pluginlib',
                                            'robot_localization',
                                            'robot_state_publisher',
                                            'roscpp',
                                            'rospy',
                                            'rqt_gui',
                                            'rqt_gui_py',
                                            'sensor_msgs',
                                            'serial',
                                            'std_msgs',
                                            'std_srvs',
                                            'tf',
                                            'twist_mux',
                                            'xacro']),
              'internal_dependencies': set(['kinect2_description',
                                            'velodyne_description8']),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thorvald__ubuntu_xenial_amd64/',
              'packages': {'thorvald': {'authors': '',
                                        'deps': set(['catkin',
                                                     'thorvald_2dnav',
                                                     'thorvald_base',
                                                     'thorvald_bringup',
                                                     'thorvald_can_devices',
                                                     'thorvald_description',
                                                     'thorvald_gui',
                                                     'thorvald_msgs',
                                                     'thorvald_teleop',
                                                     'thorvald_twist_mux']),
                                        'description': 'Metapackage for Thorvald II software',
                                        'license': 'TODO',
                                        'maintainers': ['Lars Grimstad'],
                                        'name': 'thorvald',
                                        'repository': 'thorvald',
                                        'status': 'released'},
                           'thorvald_2dnav': {'authors': ['Lars Grimstad'],
                                              'deps': set(['amcl',
                                                           'catkin',
                                                           'fake_localization',
                                                           'map_server',
                                                           'move_base',
                                                           'robot_localization',
                                                           'roscpp',
                                                           'rospy',
                                                           'tf']),
                                              'description': 'The thorvald_2dnav package',
                                              'license': 'Proprietary',
                                              'maintainers': ['Lars Grimstad'],
                                              'name': 'thorvald_2dnav',
                                              'repository': 'thorvald',
                                              'status': 'released'},
                           'thorvald_base': {'authors': ['Lars Grimstad'],
                                             'deps': set(['angles',
                                                          'catkin',
                                                          'cob_generic_can',
                                                          'cob_utilities',
                                                          'control_msgs',
                                                          'diagnostic_msgs',
                                                          'geometry_msgs',
                                                          'libntcan',
                                                          'libpcan',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'nav_msgs',
                                                          'pluginlib',
                                                          'roscpp',
                                                          'sensor_msgs',
                                                          'serial',
                                                          'std_msgs',
                                                          'std_srvs',
                                                          'tf',
                                                          'thorvald_can_devices',
                                                          'thorvald_description',
                                                          'thorvald_msgs']),
                                             'description': "This package handles communication between ros and the robot's CANopen network. CAN communication is by means of a PCAN-USB adapter and the excellent cob_generic_can package",
                                             'license': 'Proprietary',
                                             'maintainers': ['Lars Grimstad'],
                                             'name': 'thorvald_base',
                                             'repository': 'thorvald',
                                             'status': 'released'},
                           'thorvald_bringup': {'authors': ['Lars Grimstad'],
                                                'deps': set(['catkin',
                                                             'roscpp',
                                                             'std_msgs',
                                                             'thorvald_2dnav',
                                                             'thorvald_base',
                                                             'thorvald_description',
                                                             'thorvald_teleop',
                                                             'thorvald_twist_mux']),
                                                'description': 'Launch files for bringing up Thorvald II robots',
                                                'license': 'Proprietary',
                                                'maintainers': ['Lars Grimstad'],
                                                'name': 'thorvald_bringup',
                                                'repository': 'thorvald',
                                                'status': 'released'},
                           'thorvald_can_devices': {'authors': ['Lars Grimstad'],
                                                    'deps': set(['angles',
                                                                 'catkin',
                                                                 'cob_generic_can',
                                                                 'cob_utilities',
                                                                 'roscpp']),
                                                    'description': 'This package provide an interface for motor drives (and soon also one for batteries) connected to a CAN network.',
                                                    'license': 'Proprietary',
                                                    'maintainers': ['Lars Grimstad'],
                                                    'name': 'thorvald_can_devices',
                                                    'repository': 'thorvald',
                                                    'status': 'released'},
                           'thorvald_description': {'authors': ['Lars Grimstad'],
                                                    'deps': set(['catkin',
                                                                 'controller_manager',
                                                                 'kinect2_description',
                                                                 'robot_state_publisher',
                                                                 'roscpp',
                                                                 'rospy',
                                                                 'velodyne_description8',
                                                                 'xacro']),
                                                    'description': 'A package for generating Thorvald II model descriptions',
                                                    'license': 'Proprietary',
                                                    'maintainers': ['Lars Grimstad'],
                                                    'name': 'thorvald_description',
                                                    'repository': 'thorvald',
                                                    'status': 'released'},
                           'thorvald_example_robots': {'authors': ['Lars Grimstad'],
                                                       'deps': set(['catkin',
                                                                    'thorvald_bringup']),
                                                       'description': 'Launch files for bringing up Thorvald II robots',
                                                       'license': 'Proprietary',
                                                       'maintainers': ['Lars Grimstad'],
                                                       'name': 'thorvald_example_robots',
                                                       'repository': 'thorvald',
                                                       'status': 'released'},
                           'thorvald_gazebo_plugins': {'authors': ['Lars Grimstad'],
                                                       'deps': set(['catkin',
                                                                    'dynamic_reconfigure',
                                                                    'geometry_msgs',
                                                                    'nav_msgs',
                                                                    'roscpp',
                                                                    'std_msgs',
                                                                    'std_srvs',
                                                                    'tf',
                                                                    'thorvald_base']),
                                                       'description': 'The thorvald_gazebo_plugins package',
                                                       'license': 'Proprietary',
                                                       'maintainers': ['Lars Grimstad'],
                                                       'name': 'thorvald_gazebo_plugins',
                                                       'repository': 'thorvald',
                                                       'status': 'released'},
                           'thorvald_gui': {'authors': ['Lars Grimstad'],
                                            'deps': set(['catkin',
                                                         'rospy',
                                                         'rqt_gui',
                                                         'rqt_gui_py',
                                                         'std_msgs',
                                                         'std_srvs',
                                                         'thorvald_base']),
                                            'description': 'GUIs for the Thorvald II robot',
                                            'license': 'Proprietary',
                                            'maintainers': ['Lars Grimstad'],
                                            'name': 'thorvald_gui',
                                            'repository': 'thorvald',
                                            'status': 'released'},
                           'thorvald_msgs': {'authors': ['Lars Grimstad'],
                                             'deps': set(['catkin',
                                                          'geometry_msgs',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'std_msgs']),
                                             'description': 'The thorvald_msgs package',
                                             'license': 'Proprietary',
                                             'maintainers': ['Lars Grimstad'],
                                             'name': 'thorvald_msgs',
                                             'repository': 'thorvald',
                                             'status': 'released'},
                           'thorvald_simulator': {'authors': '',
                                                  'deps': set(['catkin',
                                                               'thorvald_base',
                                                               'thorvald_gazebo_plugins']),
                                                  'description': 'Metapackage for Thorvald II simulation software',
                                                  'license': 'TODO',
                                                  'maintainers': ['Lars Grimstad'],
                                                  'name': 'thorvald_simulator',
                                                  'repository': 'thorvald',
                                                  'status': 'released'},
                           'thorvald_teleop': {'authors': ['Lars Grimstad'],
                                               'deps': set(['actionlib_msgs',
                                                            'catkin',
                                                            'geometry_msgs',
                                                            'joy',
                                                            'roscpp',
                                                            'sensor_msgs',
                                                            'std_msgs',
                                                            'std_srvs']),
                                               'description': 'This package converts joy messages into velocity commands for the Thorvald robotic platform',
                                               'license': 'Proprietary',
                                               'maintainers': ['Lars Grimstad'],
                                               'name': 'thorvald_teleop',
                                               'repository': 'thorvald',
                                               'status': 'released'},
                           'thorvald_twist_mux': {'authors': '',
                                                  'deps': set(['catkin',
                                                               'roscpp',
                                                               'rospy',
                                                               'twist_mux']),
                                                  'description': 'The thorvald_twist_mux package',
                                                  'license': 'TODO',
                                                  'maintainers': ['Lars Grimstad'],
                                                  'name': 'thorvald_twist_mux',
                                                  'repository': 'thorvald',
                                                  'status': 'released'}},
              'required_by_repositories': set(['graspberry',
                                               'ncnr_uol',
                                               'rasberry',
                                               'uol_cmp9767m']),
              'requires_repositories': set(['depth_sensors',
                                            'velodyne_simulator8']),
              'status': 'released',
              'type': 'git',
              'url': 'https://github.com/LCAS/Thorvald.git',
              'version': 'kinetic-devel'},
 'tradr_uol': {'external_dependencies': set(['actionlib',
                                             'actionlib_msgs',
                                             'brics_actuator',
                                             'catkin',
                                             'class_loader',
                                             'cv_bridge',
                                             'dynamic_reconfigure',
                                             'geometry_msgs',
                                             'image_transport',
                                             'interactive_markers',
                                             'joy',
                                             'laser_geometry',
                                             'message_filters',
                                             'message_generation',
                                             'message_runtime',
                                             'nav_msgs',
                                             'nodelet',
                                             'octomap',
                                             'octomap_msgs',
                                             'octomap_ros',
                                             'perception_pcl',
                                             'rosconsole',
                                             'roscpp',
                                             'rosgraph',
                                             'roslib',
                                             'rospack',
                                             'rospy',
                                             'rviz',
                                             'sensor_msgs',
                                             'std_msgs',
                                             'std_srvs',
                                             'tf',
                                             'tf2_ros',
                                             'topic_tools',
                                             'visualization_msgs',
                                             'xacro']),
               'internal_dependencies': set(['exploration_msgs',
                                             'networkanalysis_msgs',
                                             'patrolling_build_graph_msgs',
                                             'pcl_catkin_c11',
                                             'pcl_conversions_c11',
                                             'pcl_ros_c11',
                                             'robot_trajectory_saver_msgs',
                                             'tradr_path_planner',
                                             'tradr_trajectory_control_msgs',
                                             'wireless_network_msgs']),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tradr_uol__ubuntu_xenial_amd64/',
               'packages': {'exploration_msgs': {'authors': '',
                                                 'deps': set(['catkin',
                                                              'geometry_msgs',
                                                              'message_generation',
                                                              'message_runtime',
                                                              'nav_msgs',
                                                              'roscpp',
                                                              'sensor_msgs',
                                                              'std_msgs',
                                                              'tf',
                                                              'visualization_msgs']),
                                                 'description': 'The exploration_msgs package',
                                                 'license': 'BSD',
                                                 'maintainers': ['Riccardo Polvara',
                                                                 'Marc Hanheide',
                                                                 'Mario Gianni'],
                                                 'name': 'exploration_msgs',
                                                 'repository': 'tradr_uol',
                                                 'status': 'released'},
                            'ms_octomap_mapping': {'authors': ['Armin Hornung'],
                                                   'deps': set(['catkin',
                                                                'ms_octomap_server']),
                                                   'description': 'Mapping tools to be used with the',
                                                   'license': 'BSD',
                                                   'maintainers': ['Riccardo Polvara',
                                                                   'Marc Hanheide',
                                                                   'Mario Gianni'],
                                                   'name': 'ms_octomap_mapping',
                                                   'repository': 'tradr_uol',
                                                   'status': 'released'},
                            'ms_octomap_server': {'authors': ['Armin Hornung'],
                                                  'deps': set(['catkin',
                                                               'dynamic_reconfigure',
                                                               'nav_msgs',
                                                               'nodelet',
                                                               'octomap',
                                                               'octomap_msgs',
                                                               'octomap_ros',
                                                               'pcl_catkin_c11',
                                                               'pcl_conversions_c11',
                                                               'pcl_ros_c11',
                                                               'roscpp',
                                                               'sensor_msgs',
                                                               'std_msgs',
                                                               'std_srvs',
                                                               'visualization_msgs']),
                                                  'description': 'octomap_server loads a 3D map (as Octree-based OctoMap) and distributes it to other nodes in a compact binary format. It also allows to incrementally build 3D OctoMaps, and provides map saving in the node octomap_saver.',
                                                  'license': 'BSD',
                                                  'maintainers': ['Riccardo Polvara',
                                                                  'Marc Hanheide',
                                                                  'Mario Gianni'],
                                                  'name': 'ms_octomap_server',
                                                  'repository': 'tradr_uol',
                                                  'status': 'released'},
                            'networkanalysis_msgs': {'authors': '',
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
                                                                  'catkin',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'std_msgs']),
                                                     'description': 'Network analysis package in ROS, messages. Developed for TRADR-TJEX',
                                                     'license': 'BSD',
                                                     'maintainers': ['Riccardo Polvara',
                                                                     'Marc Hanheide',
                                                                     'Mario Gianni'],
                                                     'name': 'networkanalysis_msgs',
                                                     'repository': 'tradr_uol',
                                                     'status': 'released'},
                            'nifti_launchers': {'authors': ['Francis Colas'],
                                                'deps': set(['catkin']),
                                                'description': 'Global launchers and configuration files',
                                                'license': 'BSD',
                                                'maintainers': ['Riccardo Polvara',
                                                                'Marc Hanheide',
                                                                'Mario Gianni'],
                                                'name': 'nifti_launchers',
                                                'repository': 'tradr_uol',
                                                'status': 'released'},
                            'nifti_robot_description': {'authors': '',
                                                        'deps': set(['catkin',
                                                                     'dynamic_reconfigure',
                                                                     'rosgraph',
                                                                     'rospack',
                                                                     'rospy',
                                                                     'xacro']),
                                                        'description': 'The package containing the NIFTI robot 3D model data which can be loaded in Rviz.',
                                                        'license': 'BSD',
                                                        'maintainers': ['Riccardo Polvara',
                                                                        'Marc Hanheide',
                                                                        'Mario Gianni'],
                                                        'name': 'nifti_robot_description',
                                                        'repository': 'tradr_uol',
                                                        'status': 'released'},
                            'nifti_robot_driver_msgs': {'authors': ['Francis Colas'],
                                                        'deps': set(['catkin',
                                                                     'geometry_msgs',
                                                                     'message_generation',
                                                                     'message_runtime',
                                                                     'nav_msgs',
                                                                     'std_msgs']),
                                                        'description': 'The nifti_robot_driver_msgs package',
                                                        'license': 'BSD',
                                                        'maintainers': ['Riccardo Polvara',
                                                                        'Marc Hanheide',
                                                                        'Mario Gianni'],
                                                        'name': 'nifti_robot_driver_msgs',
                                                        'repository': 'tradr_uol',
                                                        'status': 'released'},
                            'nifti_teleop': {'authors': ['Francis Colas',
                                                         u'Renaud Dub\xe9',
                                                         'Abel Gawel',
                                                         'Martin Pecka'],
                                             'deps': set(['actionlib',
                                                          'catkin',
                                                          'geometry_msgs',
                                                          'joy',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'nifti_robot_driver_msgs',
                                                          'rospy',
                                                          'sensor_msgs',
                                                          'stamped_msgs',
                                                          'std_msgs',
                                                          'tf',
                                                          'topic_tools']),
                                             'description': 'The nifti_teleop package',
                                             'license': 'BSD',
                                             'maintainers': ['Riccardo Polvara',
                                                             'Marc Hanheide',
                                                             'Mario Gianni'],
                                             'name': 'nifti_teleop',
                                             'repository': 'tradr_uol',
                                             'status': 'released'},
                            'patrolling_build_graph_msgs': {'authors': '',
                                                            'deps': set(['catkin',
                                                                         'geometry_msgs',
                                                                         'message_generation',
                                                                         'message_runtime',
                                                                         'nav_msgs',
                                                                         'roscpp',
                                                                         'sensor_msgs',
                                                                         'std_msgs',
                                                                         'tf',
                                                                         'visualization_msgs']),
                                                            'description': 'The patrolling_build_graph_msgs package',
                                                            'license': 'BSD',
                                                            'maintainers': ['Riccardo Polvara',
                                                                            'Marc Hanheide',
                                                                            'Mario Gianni'],
                                                            'name': 'patrolling_build_graph_msgs',
                                                            'repository': 'tradr_uol',
                                                            'status': 'released'},
                            'robot_trajectory_saver_msgs': {'authors': '',
                                                            'deps': set(['actionlib',
                                                                         'catkin',
                                                                         'geometry_msgs',
                                                                         'message_generation',
                                                                         'message_runtime',
                                                                         'nav_msgs',
                                                                         'roscpp',
                                                                         'rospy',
                                                                         'sensor_msgs',
                                                                         'std_msgs',
                                                                         'tf',
                                                                         'visualization_msgs']),
                                                            'description': 'The robot_trajectory_saver_msgs package',
                                                            'license': 'BSD',
                                                            'maintainers': ['Riccardo Polvara',
                                                                            'Marc Hanheide',
                                                                            'Mario Gianni'],
                                                            'name': 'robot_trajectory_saver_msgs',
                                                            'repository': 'tradr_uol',
                                                            'status': 'released'},
                            'stamped_msgs': {'authors': '',
                                             'deps': set(['catkin',
                                                          'message_generation',
                                                          'message_runtime',
                                                          'std_msgs']),
                                             'description': 'std_msgs with headers (timestamps).',
                                             'license': 'TRADR',
                                             'maintainers': ['Riccardo Polvara',
                                                             'Marc Hanheide',
                                                             'Mario Gianni'],
                                             'name': 'stamped_msgs',
                                             'repository': 'tradr_uol',
                                             'status': 'released'},
                            'tradr_path_planner': {'authors': '',
                                                   'deps': set(['actionlib',
                                                                'actionlib_msgs',
                                                                'catkin',
                                                                'dynamic_reconfigure',
                                                                'geometry_msgs',
                                                                'interactive_markers',
                                                                'laser_geometry',
                                                                'nav_msgs',
                                                                'networkanalysis_msgs',
                                                                'pcl_catkin_c11',
                                                                'pcl_conversions_c11',
                                                                'pcl_ros_c11',
                                                                'robot_trajectory_saver_msgs',
                                                                'roscpp',
                                                                'rospy',
                                                                'std_msgs',
                                                                'tf',
                                                                'tradr_trajectory_control_msgs',
                                                                'wireless_network_msgs']),
                                                   'description': 'The tradr_path_planner package - path planner',
                                                   'license': 'BSD',
                                                   'maintainers': ['Riccardo Polvara',
                                                                   'Marc Hanheide',
                                                                   'Mario Gianni'],
                                                   'name': 'tradr_path_planner',
                                                   'repository': 'tradr_uol',
                                                   'status': 'released'},
                            'tradr_path_planner_rviz_wp_plugin': {'authors': '',
                                                                  'deps': set(['catkin',
                                                                               'class_loader',
                                                                               'dynamic_reconfigure',
                                                                               'exploration_msgs',
                                                                               'geometry_msgs',
                                                                               'message_filters',
                                                                               'nav_msgs',
                                                                               'patrolling_build_graph_msgs',
                                                                               'pcl_catkin_c11',
                                                                               'pcl_conversions_c11',
                                                                               'pcl_ros_c11',
                                                                               'rviz',
                                                                               'std_msgs',
                                                                               'tf',
                                                                               'tradr_path_planner',
                                                                               'tradr_trajectory_control_msgs',
                                                                               'wireless_network_msgs']),
                                                                  'description': 'The tradr_path_planner_rviz_wp_plugin package',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Riccardo Polvara',
                                                                                  'Marc Hanheide',
                                                                                  'Mario Gianni'],
                                                                  'name': 'tradr_path_planner_rviz_wp_plugin',
                                                                  'repository': 'tradr_uol',
                                                                  'status': 'released'},
                            'tradr_trajectory_control': {'authors': '',
                                                         'deps': set(['actionlib',
                                                                      'actionlib_msgs',
                                                                      'catkin',
                                                                      'geometry_msgs',
                                                                      'message_runtime',
                                                                      'nav_msgs',
                                                                      'nifti_robot_driver_msgs',
                                                                      'nifti_teleop',
                                                                      'roscpp',
                                                                      'sensor_msgs',
                                                                      'std_msgs',
                                                                      'tf',
                                                                      'tradr_path_planner',
                                                                      'tradr_trajectory_control_msgs',
                                                                      'visualization_msgs']),
                                                         'description': 'The trajectory control package',
                                                         'license': 'BSD',
                                                         'maintainers': ['Riccardo Polvara',
                                                                         'Marc Hanheide',
                                                                         'Mario Gianni'],
                                                         'name': 'tradr_trajectory_control',
                                                         'repository': 'tradr_uol',
                                                         'status': 'released'},
                            'tradr_trajectory_control_msgs': {'authors': '',
                                                              'deps': set(['actionlib',
                                                                           'actionlib_msgs',
                                                                           'catkin',
                                                                           'geometry_msgs',
                                                                           'message_generation',
                                                                           'message_runtime',
                                                                           'nav_msgs',
                                                                           'nifti_robot_driver_msgs',
                                                                           'roscpp',
                                                                           'sensor_msgs',
                                                                           'std_msgs',
                                                                           'tf',
                                                                           'visualization_msgs']),
                                                              'description': 'The tradr_trajectory_control_msgs package',
                                                              'license': 'BSD',
                                                              'maintainers': ['Riccardo Polvara',
                                                                              'Marc Hanheide',
                                                                              'Mario Gianni'],
                                                              'name': 'tradr_trajectory_control_msgs',
                                                              'repository': 'tradr_uol',
                                                              'status': 'released'},
                            'vrep_common': {'authors': ['Marc'],
                                            'deps': set(['catkin',
                                                         'message_generation',
                                                         'message_runtime',
                                                         'roscpp',
                                                         'sensor_msgs',
                                                         'std_msgs']),
                                            'description': 'Common messages',
                                            'license': 'GPLv3',
                                            'maintainers': ['Riccardo Polvara',
                                                            'Marc Hanheide',
                                                            'Mario Gianni'],
                                            'name': 'vrep_common',
                                            'repository': 'tradr_uol',
                                            'status': 'released'},
                            'vrep_ugv_plugin': {'authors': ['Marc'],
                                                'deps': set(['brics_actuator',
                                                             'catkin',
                                                             'cv_bridge',
                                                             'image_transport',
                                                             'nifti_robot_driver_msgs',
                                                             'perception_pcl',
                                                             'rosconsole',
                                                             'roscpp',
                                                             'roslib',
                                                             'sensor_msgs',
                                                             'std_msgs',
                                                             'tf',
                                                             'tf2_ros',
                                                             'vrep_common']),
                                                'description': 'V-REP plugin for ROS interface - modified by Alcor for enabling track_vel_cmd messages for the ugv',
                                                'license': 'GPLv3',
                                                'maintainers': ['Riccardo Polvara',
                                                                'Marc Hanheide',
                                                                'Mario Gianni'],
                                                'name': 'vrep_ugv_plugin',
                                                'repository': 'tradr_uol',
                                                'status': 'released'},
                            'vrep_ugv_simulation': {'authors': ['Luigi Freda and Mario Gianni'],
                                                    'deps': set(['catkin']),
                                                    'description': 'The VREP UGV simulation package',
                                                    'license': 'BSD',
                                                    'maintainers': ['Riccardo Polvara',
                                                                    'Marc Hanheide',
                                                                    'Mario Gianni'],
                                                    'name': 'vrep_ugv_simulation',
                                                    'repository': 'tradr_uol',
                                                    'status': 'released'},
                            'wireless_network_msgs': {'authors': ['Ramviyas Parasuraman',
                                                                  'Sergio Caccamo'],
                                                      'deps': set(['catkin',
                                                                   'message_generation',
                                                                   'message_runtime',
                                                                   'roscpp',
                                                                   'rospy',
                                                                   'sensor_msgs',
                                                                   'std_msgs']),
                                                      'description': 'A set of useful messages for the TRADR project related to Wireless network monitoring, mapping and predictions',
                                                      'license': 'BSD',
                                                      'maintainers': ['Riccardo Polvara',
                                                                      'Marc Hanheide',
                                                                      'Mario Gianni'],
                                                      'name': 'wireless_network_msgs',
                                                      'repository': 'tradr_uol',
                                                      'status': 'released'}},
               'required_by_repositories': set(['ncnr_uol']),
               'requires_repositories': set(['pcl_catkin_c11',
                                             'pcl_conversions_c11',
                                             'perception_pcl_c11']),
               'status': 'released',
               'type': 'git',
               'url': 'https://github.com/LCAS/tradr_uol.git',
               'version': 'master'},
 'turtlebot_apps': {'external_dependencies': set(['actionlib',
                                                  'actionlib_msgs',
                                                  'amcl',
                                                  'catkin',
                                                  'cmake_modules',
                                                  'compressed_image_transport',
                                                  'cv_bridge',
                                                  'depth_image_proc',
                                                  'dwa_local_planner',
                                                  'dynamic_reconfigure',
                                                  'geometry_msgs',
                                                  'gmapping',
                                                  'image_geometry',
                                                  'image_transport',
                                                  'kobuki_auto_docking',
                                                  'map_server',
                                                  'message_generation',
                                                  'message_runtime',
                                                  'move_base',
                                                  'nav_msgs',
                                                  'nodelet',
                                                  'python_orocos_kdl',
                                                  'robot_pose_publisher',
                                                  'roscpp',
                                                  'rospy',
                                                  'sensor_msgs',
                                                  'std_msgs',
                                                  'tf',
                                                  'topic_tools',
                                                  'turtlebot_bringup',
                                                  'turtlebot_msgs',
                                                  'turtlebot_teleop',
                                                  'visualization_msgs',
                                                  'warehouse_ros',
                                                  'world_canvas_server']),
                    'internal_dependencies': set([]),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_apps__ubuntu_xenial_amd64/',
                    'packages': {'turtlebot_actions': {'authors': ['Helen Oleynikova',
                                                                   'Melonee Wise'],
                                                       'deps': set(['actionlib',
                                                                    'actionlib_msgs',
                                                                    'catkin',
                                                                    'cmake_modules',
                                                                    'cv_bridge',
                                                                    'geometry_msgs',
                                                                    'image_geometry',
                                                                    'image_transport',
                                                                    'message_generation',
                                                                    'message_runtime',
                                                                    'roscpp',
                                                                    'tf',
                                                                    'turtlebot_bringup']),
                                                       'description': 'turtlebot_actions provides several basic actionlib actions for the TurtleBot.',
                                                       'license': 'BSD',
                                                       'maintainers': ['Marc Hanheide'],
                                                       'name': 'turtlebot_actions',
                                                       'repository': 'turtlebot_apps',
                                                       'status': 'released'},
                                 'turtlebot_apps': {'authors': '',
                                                    'deps': set(['catkin',
                                                                 'turtlebot_actions',
                                                                 'turtlebot_calibration',
                                                                 'turtlebot_follower',
                                                                 'turtlebot_navigation',
                                                                 'turtlebot_rapps']),
                                                    'description': 'turtlebot_apps is a group of simple demos and exmaples to run on your TurtleBot to help you get started with ROS and TurtleBot.',
                                                    'license': 'BSD',
                                                    'maintainers': ['Marc Hanheide'],
                                                    'name': 'turtlebot_apps',
                                                    'repository': 'turtlebot_apps',
                                                    'status': 'released'},
                                 'turtlebot_calibration': {'authors': ['Wim Meeussen'],
                                                           'deps': set(['catkin',
                                                                        'geometry_msgs',
                                                                        'message_generation',
                                                                        'message_runtime',
                                                                        'nav_msgs',
                                                                        'python_orocos_kdl',
                                                                        'rospy',
                                                                        'sensor_msgs',
                                                                        'std_msgs',
                                                                        'turtlebot_bringup']),
                                                           'description': 'turtlebot_calibration',
                                                           'license': 'BSD',
                                                           'maintainers': ['Marc Hanheide'],
                                                           'name': 'turtlebot_calibration',
                                                           'repository': 'turtlebot_apps',
                                                           'status': 'released'},
                                 'turtlebot_follower': {'authors': ['Tony Pratkanis'],
                                                        'deps': set(['catkin',
                                                                     'depth_image_proc',
                                                                     'dynamic_reconfigure',
                                                                     'nodelet',
                                                                     'roscpp',
                                                                     'topic_tools',
                                                                     'turtlebot_bringup',
                                                                     'turtlebot_msgs',
                                                                     'turtlebot_teleop',
                                                                     'visualization_msgs']),
                                                        'description': 'Follower for the turtlebot. Follows humans and robots around by following the centroid of a box points in front of the turtlebot.',
                                                        'license': 'BSD',
                                                        'maintainers': ['Marc Hanheide'],
                                                        'name': 'turtlebot_follower',
                                                        'repository': 'turtlebot_apps',
                                                        'status': 'released'},
                                 'turtlebot_navigation': {'authors': ['Tully Foote'],
                                                          'deps': set(['amcl',
                                                                       'catkin',
                                                                       'dwa_local_planner',
                                                                       'gmapping',
                                                                       'map_server',
                                                                       'move_base',
                                                                       'roscpp',
                                                                       'sensor_msgs',
                                                                       'tf',
                                                                       'turtlebot_bringup']),
                                                          'description': 'turtlebot_navigation',
                                                          'license': 'BSD',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'turtlebot_navigation',
                                                          'repository': 'turtlebot_apps',
                                                          'status': 'released'},
                                 'turtlebot_rapps': {'authors': '',
                                                     'deps': set(['catkin',
                                                                  'compressed_image_transport',
                                                                  'kobuki_auto_docking',
                                                                  'robot_pose_publisher',
                                                                  'tf',
                                                                  'topic_tools',
                                                                  'turtlebot_bringup',
                                                                  'turtlebot_follower',
                                                                  'turtlebot_navigation',
                                                                  'turtlebot_teleop',
                                                                  'warehouse_ros',
                                                                  'world_canvas_server']),
                                                     'description': "The core set of turtlebot 'app manager' apps are defined in this package.",
                                                     'license': 'BSD',
                                                     'maintainers': ['Marc Hanheide'],
                                                     'name': 'turtlebot_rapps',
                                                     'repository': 'turtlebot_apps',
                                                     'status': 'released'}},
                    'required_by_repositories': set(['lcas_teaching',
                                                     'turtlebot_simulator']),
                    'requires_repositories': set([]),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/LCAS/turtlebot_apps.git',
                    'version': 'indigo'},
 'turtlebot_simulator': {'external_dependencies': set(['catkin',
                                                       'depthimage_to_laserscan',
                                                       'diagnostic_aggregator',
                                                       'gazebo_ros',
                                                       'kobuki_gazebo_plugins',
                                                       'navigation',
                                                       'robot_pose_ekf',
                                                       'robot_state_publisher',
                                                       'stage_ros',
                                                       'stdr_gui',
                                                       'stdr_resources',
                                                       'stdr_robot',
                                                       'stdr_server',
                                                       'turtlebot_bringup',
                                                       'turtlebot_description',
                                                       'xacro',
                                                       'yocs_cmd_vel_mux',
                                                       'yocs_velocity_smoother',
                                                       'yocs_virtual_sensor']),
                         'internal_dependencies': set(['turtlebot_navigation']),
                         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_simulator__ubuntu_xenial_amd64/',
                         'packages': {'turtlebot_gazebo': {'authors': ['Willow Garage'],
                                                           'deps': set(['catkin',
                                                                        'depthimage_to_laserscan',
                                                                        'diagnostic_aggregator',
                                                                        'gazebo_ros',
                                                                        'kobuki_gazebo_plugins',
                                                                        'robot_pose_ekf',
                                                                        'robot_state_publisher',
                                                                        'turtlebot_bringup',
                                                                        'turtlebot_description',
                                                                        'turtlebot_navigation',
                                                                        'xacro',
                                                                        'yocs_cmd_vel_mux']),
                                                           'description': 'Gazebo launchers and worlds for TurtleBot simulation',
                                                           'license': 'BSD',
                                                           'maintainers': ['Marc Hanheide'],
                                                           'name': 'turtlebot_gazebo',
                                                           'repository': 'turtlebot_simulator',
                                                           'status': 'released'},
                                      'turtlebot_simulator': {'authors': ['Willow'],
                                                              'deps': set(['catkin',
                                                                           'turtlebot_gazebo',
                                                                           'turtlebot_stage',
                                                                           'turtlebot_stdr']),
                                                              'description': 'Catkin metapackage for the turtlebot_simulator stack',
                                                              'license': 'BSD',
                                                              'maintainers': ['Marc Hanheide'],
                                                              'name': 'turtlebot_simulator',
                                                              'repository': 'turtlebot_simulator',
                                                              'status': 'released'},
                                      'turtlebot_stage': {'authors': ['Jorge Santos'],
                                                          'deps': set(['catkin',
                                                                       'navigation',
                                                                       'stage_ros',
                                                                       'turtlebot_bringup',
                                                                       'turtlebot_navigation',
                                                                       'yocs_velocity_smoother',
                                                                       'yocs_virtual_sensor']),
                                                          'description': 'Stage version of turtlebot simulation. Convenient to test 2D-navigation related stuffs',
                                                          'license': 'BSD',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'turtlebot_stage',
                                                          'repository': 'turtlebot_simulator',
                                                          'status': 'released'},
                                      'turtlebot_stdr': {'authors': ['Mehdi Tlili'],
                                                         'deps': set(['catkin',
                                                                      'navigation',
                                                                      'stdr_gui',
                                                                      'stdr_resources',
                                                                      'stdr_robot',
                                                                      'stdr_server',
                                                                      'turtlebot_bringup',
                                                                      'yocs_velocity_smoother',
                                                                      'yocs_virtual_sensor']),
                                                         'description': 'Stdr version of turtlebot simulation. Convenient to test 2D-navigation related stuffs',
                                                         'license': 'BSD',
                                                         'maintainers': ['Marc Hanheide'],
                                                         'name': 'turtlebot_stdr',
                                                         'repository': 'turtlebot_simulator',
                                                         'status': 'released'}},
                         'required_by_repositories': set(['lcas_teaching']),
                         'requires_repositories': set(['turtlebot_apps']),
                         'status': 'released',
                         'type': 'git',
                         'url': 'https://github.com/LCAS/turtlebot_simulator.git',
                         'version': 'indigo'},
 'twitter_bootstrap': {'external_dependencies': set(['catkin']),
                       'internal_dependencies': set([]),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__twitter_bootstrap__ubuntu_xenial_amd64/',
                       'packages': {'twitter_bootstrap': {'authors': '',
                                                          'deps': set(['catkin']),
                                                          'description': 'This package contains the source for Bootstrap and exposes it to catkin in a way that makes it useable within ROS nodes which create webpages. All code under bootstrap is licensed and authored according to the original documentation of that package.',
                                                          'license': 'MIT',
                                                          'maintainers': ['Nick Hawes'],
                                                          'name': 'twitter_bootstrap',
                                                          'repository': 'twitter_bootstrap',
                                                          'status': 'released'}},
                       'required_by_repositories': set(['strands_ui']),
                       'requires_repositories': set([]),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://github.com/strands-project/twitter_bootstrap.git',
                       'version': 'master'},
 'um7': {'external_dependencies': set(['catkin',
                                       'geometry_msgs',
                                       'message_generation',
                                       'message_runtime',
                                       'roscpp',
                                       'roslint',
                                       'sensor_msgs',
                                       'serial',
                                       'std_msgs',
                                       'tf',
                                       'tf2_geometry_msgs']),
         'internal_dependencies': set([]),
         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__um7__ubuntu_xenial_amd64/',
         'packages': {'um7': {'authors': ['Mike Purvis', 'Alex Brown'],
                              'deps': set(['catkin',
                                           'geometry_msgs',
                                           'message_generation',
                                           'message_runtime',
                                           'roscpp',
                                           'roslint',
                                           'sensor_msgs',
                                           'serial',
                                           'std_msgs',
                                           'tf',
                                           'tf2_geometry_msgs']),
                              'description': 'The um7 package provides a C++ implementation of the CH Robotics serial protocol, and a corresponding ROS node for publishing standard ROS orientation topics from a UM7.',
                              'license': 'BSD',
                              'maintainers': ['Michael Hutchinson',
                                              'Michael Hutchinson'],
                              'name': 'um7',
                              'repository': 'um7',
                              'status': 'released'}},
         'required_by_repositories': set(['rasberry']),
         'requires_repositories': set([]),
         'status': 'released',
         'type': 'git',
         'url': 'https://github.com/LCAS/um7.git',
         'version': 'indigo-devel'},
 'uol_cmp9767m': {'external_dependencies': set(['catkin',
                                                'cv_bridge',
                                                'geometry_msgs',
                                                'map_server',
                                                'message_generation',
                                                'message_runtime',
                                                'nav_msgs',
                                                'nodelet',
                                                'pcl_ros',
                                                'roscpp',
                                                'rospy',
                                                'rostest',
                                                'sensor_msgs',
                                                'std_msgs']),
                  'internal_dependencies': set(['kinect2_description',
                                                'thorvald_base',
                                                'thorvald_description',
                                                'thorvald_gazebo_plugins',
                                                'thorvald_twist_mux',
                                                'topological_navigation',
                                                'uol_cmp9767m_base',
                                                'velodyne_description8',
                                                'velodyne_gazebo_plugins8']),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__uol_cmp9767m__ubuntu_xenial_amd64/',
                  'packages': {'uol_cmp9767m_base': {'authors': ['mhanheide',
                                                                 'gpdas'],
                                                     'deps': set(['catkin',
                                                                  'kinect2_description',
                                                                  'map_server',
                                                                  'nav_msgs',
                                                                  'roscpp',
                                                                  'rospy',
                                                                  'sensor_msgs',
                                                                  'std_msgs',
                                                                  'thorvald_base',
                                                                  'thorvald_description',
                                                                  'thorvald_gazebo_plugins',
                                                                  'thorvald_twist_mux',
                                                                  'velodyne_description8',
                                                                  'velodyne_gazebo_plugins8']),
                                                     'description': 'The uol_cmp9767m_base package',
                                                     'license': 'TODO',
                                                     'maintainers': ['mhanheide'],
                                                     'name': 'uol_cmp9767m_base',
                                                     'repository': 'uol_cmp9767m',
                                                     'status': 'released'},
                               'uol_cmp9767m_tutorial': {'authors': ['mhanheide',
                                                                     'gcielniak',
                                                                     'gpdas'],
                                                         'deps': set(['catkin',
                                                                      'cv_bridge',
                                                                      'geometry_msgs',
                                                                      'message_generation',
                                                                      'message_runtime',
                                                                      'nav_msgs',
                                                                      'nodelet',
                                                                      'pcl_ros',
                                                                      'rospy',
                                                                      'rostest',
                                                                      'sensor_msgs',
                                                                      'std_msgs',
                                                                      'topological_navigation',
                                                                      'uol_cmp9767m_base']),
                                                         'description': 'The uol_cmp9767m_tutorial package',
                                                         'license': 'TODO',
                                                         'maintainers': ['mhanheide'],
                                                         'name': 'uol_cmp9767m_tutorial',
                                                         'repository': 'uol_cmp9767m',
                                                         'status': 'released'}},
                  'required_by_repositories': set([]),
                  'requires_repositories': set(['depth_sensors',
                                                'strands_navigation',
                                                'thorvald',
                                                'velodyne_simulator8']),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/LCAS/CMP9767M.git',
                  'version': 'master'},
 'v4r': {'external_dependencies': set(['assimp',
                                       'boost',
                                       'glut',
                                       'libdevil-dev',
                                       'libglew-dev',
                                       'libglm-dev',
                                       'libgoogle-glog-dev',
                                       'libopencv-dev',
                                       'libopenni-dev',
                                       'libopenni2-dev',
                                       'libpcl-all-dev',
                                       'libqt4-dev',
                                       'libqt4-opengl-dev',
                                       'libsvm-dev',
                                       'libx11-dev',
                                       'libxi-dev',
                                       'libxinerama-dev',
                                       'libxrandr',
                                       'suitesparse']),
         'internal_dependencies': set([]),
         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__v4r__ubuntu_xenial_amd64/',
         'packages': {'v4r': {'authors': [],
                              'deps': set(['assimp',
                                           'boost',
                                           'glut',
                                           'libdevil-dev',
                                           'libglew-dev',
                                           'libglm-dev',
                                           'libgoogle-glog-dev',
                                           'libopencv-dev',
                                           'libopenni-dev',
                                           'libopenni2-dev',
                                           'libpcl-all-dev',
                                           'libqt4-dev',
                                           'libqt4-opengl-dev',
                                           'libsvm-dev',
                                           'libx11-dev',
                                           'libxi-dev',
                                           'libxinerama-dev',
                                           'libxrandr',
                                           'suitesparse']),
                              'description': u'The Vision for Robotics Library of ACIN TUW',
                              'license': 'MIT',
                              'maintainers': ['Thomas Faeulhammer',
                                              'Sergey Alexandrov',
                                              'Michael Zillich'],
                              'name': 'v4r',
                              'repository': 'v4r',
                              'status': 'source'}},
         'required_by_repositories': set([]),
         'requires_repositories': set([]),
         'status': 'source',
         'type': 'git',
         'url': 'https://github.com/strands-project/v4r.git',
         'version': 'master'},
 'velodyne_oru': {'external_dependencies': set(['angles',
                                                'catkin',
                                                'diagnostic_updater',
                                                'dynamic_reconfigure',
                                                'nodelet',
                                                'roscpp',
                                                'roslaunch',
                                                'roslib',
                                                'roslint',
                                                'rostest',
                                                'rosunit',
                                                'sensor_msgs',
                                                'tf',
                                                'tf2_ros',
                                                'velodyne',
                                                'velodyne_driver',
                                                'velodyne_msgs']),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_oru__ubuntu_xenial_amd64/',
                  'packages': {'velodyne_pointcloud_oru': {'authors': '',
                                                           'deps': set(['angles',
                                                                        'catkin',
                                                                        'diagnostic_updater',
                                                                        'dynamic_reconfigure',
                                                                        'nodelet',
                                                                        'roscpp',
                                                                        'roslaunch',
                                                                        'roslib',
                                                                        'roslint',
                                                                        'rostest',
                                                                        'rosunit',
                                                                        'sensor_msgs',
                                                                        'tf',
                                                                        'tf2_ros',
                                                                        'velodyne',
                                                                        'velodyne_driver',
                                                                        'velodyne_msgs']),
                                                           'description': 'Copy of velodyne_pointcloud - Point cloud conversions for Velodyne 3D LIDARs.',
                                                           'license': 'BSD',
                                                           'maintainers': ['Daniel Adolfsson'],
                                                           'name': 'velodyne_pointcloud_oru',
                                                           'repository': 'velodyne_oru',
                                                           'status': 'released'}},
                  'required_by_repositories': set(['ndt_core', 'ndt_tools']),
                  'requires_repositories': set([]),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/dan11003/velodyne_pointcloud_oru',
                  'version': 'master'},
 'velodyne_simulator8': {'external_dependencies': set(['catkin',
                                                       'roscpp',
                                                       'sensor_msgs',
                                                       'tf',
                                                       'urdf',
                                                       'xacro']),
                         'internal_dependencies': set([]),
                         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_simulator8__ubuntu_xenial_amd64/',
                         'packages': {'velodyne_description8': {'authors': ['Kevin Hallenbeck'],
                                                                'deps': set(['catkin',
                                                                             'urdf',
                                                                             'xacro']),
                                                                'description': 'URDF and meshes describing Velodyne laser scanners.',
                                                                'license': 'BSD',
                                                                'maintainers': ['Manuel Fernandez-Carmona'],
                                                                'name': 'velodyne_description8',
                                                                'repository': 'velodyne_simulator8',
                                                                'status': 'released'},
                                      'velodyne_gazebo_plugins8': {'authors': ['Kevin Hallenbeck'],
                                                                   'deps': set(['catkin',
                                                                                'roscpp',
                                                                                'sensor_msgs',
                                                                                'tf']),
                                                                   'description': 'Gazebo plugin to provide simulated data from Velodyne laser scanners.',
                                                                   'license': 'BSD',
                                                                   'maintainers': ['Manuel Fernandez-Carmona'],
                                                                   'name': 'velodyne_gazebo_plugins8',
                                                                   'repository': 'velodyne_simulator8',
                                                                   'status': 'released'},
                                      'velodyne_simulator8': {'authors': ['Kevin Hallenbeck'],
                                                              'deps': set(['catkin',
                                                                           'velodyne_description8',
                                                                           'velodyne_gazebo_plugins8']),
                                                              'description': 'Metapackage allowing easy installation of Velodyne simulation components.',
                                                              'license': 'BSD',
                                                              'maintainers': ['Manuel Fernandez-Carmona'],
                                                              'name': 'velodyne_simulator8',
                                                              'repository': 'velodyne_simulator8',
                                                              'status': 'released'}},
                         'required_by_repositories': set(['ncnr_uol',
                                                          'oru_navigation',
                                                          'thorvald',
                                                          'uol_cmp9767m']),
                         'requires_repositories': set([]),
                         'status': 'released',
                         'type': 'git',
                         'url': 'https://github.com/LCAS/velodyne_simulator.git',
                         'version': 'gazebo8'},
 'whycon': {'external_dependencies': set([]),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__whycon__ubuntu_xenial_amd64/',
            'packages': {},
            'required_by_repositories': set([]),
            'requires_repositories': set([]),
            'status': 'source',
            'type': 'git',
            'url': 'https://github.com/LCAS/whycon.git',
            'version': 'master'}}
This is an overview of repositories and packages that form part of the distribution. _This page is autogenerated for ROS distribution `kinetic`._

_Dependency Graph (download as [PDF](repos-kinetic.pdf))_
[![repos](repos-kinetic.svg)](repos-kinetic.svg)

## Install released packages
See the [documentation](https://github.com/LCAS/rosdistro/wiki#using-the-l-cas-repository-if-you-just-want-to-use-our-software) to enable the Ubuntu repositories to be ready to install binary releases. To install all packages documented here, simply run 

```
sudo apt install <PACKAGENAME>
```

after having enabled the repositories.

---

# acado
Source Code: https://github.com/LCAS/acado.git (branch: `stable`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__acado__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__acado__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: acado
    uri: https://github.com/LCAS/acado.git
    version: stable
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`acado`](apt://ros-kinetic-acado): _ACADO Toolkit_ | Marc Hanheide |  | LGPLv3 |
---

# bayes_tracking
Source Code: https://github.com/LCAS/bayestracking.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__bayes_tracking__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__bayes_tracking__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: bayes_tracking
    uri: https://github.com/LCAS/bayestracking.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`bayes_tracking`](apt://ros-kinetic-bayes-tracking): _The bayestracking package uses extended or unscented Kalman filters to track movement. The constant velocity model has been designed to track the movement of people in cartesian space in particular._ | Christian Dondrup, Marc Hanheide | Nicola Bellotto | MIT |
---

# catkin_simple
Source Code: https://github.com/LCAS/catkin_simple.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__catkin_simple__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__catkin_simple__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: catkin_simple
    uri: https://github.com/LCAS/catkin_simple.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`catkin_simple`](apt://ros-kinetic-catkin-simple): _catkin, simpler_ | Marc Hanheide | William Woodall, Dirk Thomas | BSD |
---

# coordination_oru_ros
Source Code: https://github.com/FedericoPecora/coordination_oru_ros.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__coordination_oru_ros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__coordination_oru_ros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: coordination_oru_ros
    uri: https://github.com/FedericoPecora/coordination_oru_ros.git
    version: master
```

__depends on the following repositories:__

[`genjava`](#genjava)
, [`oru_navigation`](#oru_navigation)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`coordination_oru_msgs`](apt://ros-kinetic-coordination-oru-msgs): _The coordination_oru_msgs package_ | Marc Hanheide |  | TODO |
| [`coordination_oru_ros`](apt://ros-kinetic-coordination-oru-ros): _The coordination_oru_ros package_ | Federico Pecora |  | GPLv3 |
---

# depth_sensors
Source Code: https://github.com/LCAS/depth_sensors.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__depth_sensors__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__depth_sensors__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: depth_sensors
    uri: https://github.com/LCAS/depth_sensors.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`depth_sensors`](apt://ros-kinetic-depth-sensors): _URDF and meshes describing the Kinect V2 and Senz3d depth sensors._ | Manuel Fernandez | Marvin Ludersdorfer | BSD |
| [`kinect_control`](apt://ros-kinetic-kinect-control): _Publishes the state information for the Kinect stand._ | Manuel Fernandez | Marvin Ludersdorfer | BSD |
| [`kinect2_description`](apt://ros-kinetic-kinect2-description): _Description of Kinect V2 sensor on a stand. This package contains the URDF and meshes describing the Kinect V2._ | Manuel Fernandez | Marvin Ludersdorfer | BSD |
| [`kinect_description`](apt://ros-kinetic-kinect-description): _Description of Kinect V2 sensor on a stand. This package contains the URDF and meshes describing the Kinect V2 sensor and a stand to place it on._ | Marvin Ludersdorfer | Marvin Ludersdorfer | BSD |
| [`senz3d_description`](apt://ros-kinetic-senz3d-description): _Description of Senz3d sensor. This package contains the URDF and meshes describing the Senz3d web camera._ | Manuel Fernandez | Marvin Ludersdorfer | BSD |
| [`simple_description`](apt://ros-kinetic-simple-description): _Description of a very simple color camera for debugging purposes. This package contains the URDF describing a simple RGB camera._ | Manuel Fernandez | Marvin Ludersdorfer | BSD |
| [`asus_description`](apt://ros-kinetic-asus-description): _Description of Asus xtion pro live sensor._ | Manuel Fernandez | Manuel Fernandez | BSD |
---

# executive_smach_strands
Source Code: https://github.com/strands-project/executive_smach.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__executive_smach_strands__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__executive_smach_strands__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: executive_smach_strands
    uri: https://github.com/strands-project/executive_smach.git
    version: indigo-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`smach_ros`](apt://ros-kinetic-smach-ros): _The smach_ros package contains extensions for the SMACH library to integrate it tightly with ROS. For example, SMACH-ROS can call ROS services, listen to ROS topics, and integrate with_ | Marc Hanheide | Jonathan Bohren | BSD |
| [`smach`](apt://ros-kinetic-smach): _SMACH is a task-level architecture for rapidly creating complex robot behavior. At its core, SMACH is a ROS-independent Python library to build hierarchical state machines. SMACH is a new library that takes advantage of very old concepts in order to quickly create robust robot behavior with maintainable and modular code._ | Marc Hanheide | Jonathan Bohren | BSD |
| [`executive_smach`](apt://ros-kinetic-executive-smach): _This metapackage depends on the SMACH library and ROS SMACH integration packages._ | Marc Hanheide | Jonathan Bohren, Wim Meeussen | BSD |
| [`smach_msgs`](apt://ros-kinetic-smach-msgs): _this package contains a set of messages that are used by the introspection interfaces for smach._ | Marc Hanheide | Jonathan Bohren | BSD |
---

# franka_ros_lcas
Source Code: https://github.com/LCAS/franka_ros.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__franka_ros_lcas__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__franka_ros_lcas__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: franka_ros_lcas
    uri: https://github.com/LCAS/franka_ros.git
    version: kinetic-devel
- git:
    local-name: libfranka_lcas
    uri: https://github.com/LCAS/libfranka.git
    version: 0.5.0-aysnc
```

__depends on the following repositories:__

[`libfranka_lcas`](#libfranka_lcas)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`franka_ros`](apt://ros-kinetic-franka-ros): _franka_ros is a metapackage for all Franka Emika ROS packages_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_example_controllers`](apt://ros-kinetic-franka-example-controllers): _franka_example_controllers provides example code for controlling Franka Emika research robots with ros_control_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_visualization`](apt://ros-kinetic-franka-visualization): _This package contains visualization tools for Franka Emika._ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_description`](apt://ros-kinetic-franka-description): _franka_description contains URDF files and meshes of Franka Emika robots_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_hw`](apt://ros-kinetic-franka-hw): _franka_hw provides hardware interfaces for using Franka Emika research robots with ros_control_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_control`](apt://ros-kinetic-franka-control): _franka_control provides a hardware node to control a Franka Emika research robot_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_msgs`](apt://ros-kinetic-franka-msgs): _franka_msgs provides messages specific to Franka Emika research robots_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| [`franka_gripper`](apt://ros-kinetic-franka-gripper): _This package implements the franka gripper of type Franka Hand for the use in ros_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
---

# fremen
Source Code: https://github.com/strands-project/fremen.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__fremen__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__fremen__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: fremen
    uri: https://github.com/strands-project/fremen.git
    version: master
```

__depends on the following repositories:__

[`mongodb_store`](#mongodb_store)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`fremengrid`](apt://ros-kinetic-fremengrid): _Frequency Map Enhanced 3D occupancy grid - non uniform Fourier transform version_ | Tom Krajnik | Tom Krajnik | MIT |
| [`frongo`](apt://ros-kinetic-frongo): _The frongo package_ | Jaime Pulido Fentanes |  | MIT |
| [`fremen2dgrid`](apt://ros-kinetic-fremen2dgrid): _Fremen2dgrid is a tool for prediction of cells' occupancy of 2d grids based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| [`fremenarray`](apt://ros-kinetic-fremenarray): _FremenArray is a tool for prediction of large arrays of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| [`fremenserver`](apt://ros-kinetic-fremenserver): _FremenServer is a tool for prediction of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| [`frongoweb`](apt://ros-kinetic-frongoweb): _The frongoweb package_ | Marc Hanheide |  | MIT |
| [`froctomap`](apt://ros-kinetic-froctomap): _The FrOctoMap (Frequency Enhanced OctoMap) method allows for efficient volumetric representation of dynamic three-dimensional environments over long periods of time. It is based on combination of a well-established 3D mapping framework called Octomaps and an idea to model environment dynamics by its frequency spectrum (FreMeN) [3]. The proposed method allows not only for efficient representation, but also reliable prediction of the future states of dynamic three-dimensional environments._ | Tom Krajnik | Tom Krajnik | MIT |
---

# gazebo_contact_monitor
Source Code: https://github.com/LCAS/gazebo-contactMonitor.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__gazebo_contact_monitor__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__gazebo_contact_monitor__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: gazebo_contact_monitor
    uri: https://github.com/LCAS/gazebo-contactMonitor.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`contact_monitor`](apt://ros-kinetic-contact-monitor): _Monitors collisions in gazebo by checking (gazebo) topic /gazebo/default/physics/contacts" and then republishes into ROS the collision timestamp. To check that two models are colliding we provide a keyword for each models name. See launchfile for params_ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
---

# genjava
Source Code: https://github.com/LCAS/genjava.git (branch: `kinetic`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__genjava__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__genjava__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: genjava
    uri: https://github.com/LCAS/genjava.git
    version: kinetic
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`genjava`](apt://ros-kinetic-genjava): _Java ROS message and service generators._ | Marc Hanheide | Daniel Stonier | BSD |
---

# graph_map
Source Code: https://gitsvn-nt.oru.se/iliad/software/graph_map.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graph_map__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graph_map__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: graph_map
    uri: https://gitsvn-nt.oru.se/iliad/software/graph_map.git
    version: master
```

__depends on the following repositories:__

[`ndt_tools`](#ndt_tools)
, [`ndt_core`](#ndt_core)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ndt_evaluation`](apt://ros-kinetic-ndt-evaluation): _The ndt_evaluation package_ | Henrik Andreasson |  | TODO |
| [`ndt_calibration`](apt://ros-kinetic-ndt-calibration): _The ndt_calibration package_ | Henrik Andreasson, Todor Stoyanov | Henrik Andreasson | BSD |
| [`graph_map`](apt://ros-kinetic-graph-map): _The graph_map package_ | Daniel Adolfsson | Daniel Adolfsson, Henrik Andreasson | TODO |
| [`graph_localization`](apt://ros-kinetic-graph-localization): _The graph_localization package_ | Daniel Adolfsson |  | TODO |
---

# graspberry
Source Code: https://github.com/LCAS/GRASPberry.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graspberry__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__graspberry__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: graspberry
    uri: https://github.com/LCAS/GRASPberry.git
    version: master
```

__depends on the following repositories:__

[`thorvald`](#thorvald)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `graspberry_gazebo`: _The graspberry_gazebo package_ | Sariah Mghames |  | TODO |
| `graspberry_description`: _The graspberry_description package_ | Sariah Mghames |  | TODO |
| `graspberry_robot`: _The graspberry_robot package_ | Pratik Somaiya |  | TODO |
---

# iai_kinect2
Source Code: https://github.com/LCAS/iai_kinect2.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iai_kinect2__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iai_kinect2__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iai_kinect2
    uri: https://github.com/LCAS/iai_kinect2.git
    version: master
```

__depends on the following repositories:__

[`libfreenect2`](#libfreenect2)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`kinect2_calibration`](apt://ros-kinetic-kinect2-calibration): _The kinect2_calibration package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
| [`kinect2_viewer`](apt://ros-kinetic-kinect2-viewer): _The kinect2_viewer package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
| [`kinect2_registration`](apt://ros-kinetic-kinect2-registration): _The kinect2_registration package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
| [`iai_kinect2`](apt://ros-kinetic-iai-kinect2): _The iai_kinect2 metapackage_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
| [`kinect2_bridge`](apt://ros-kinetic-kinect2-bridge): _The kinect2_bridge package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
---

# iliad_distribution
Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_distribution__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_distribution__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_distribution
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_metapackage.git
    version: master
```

__depends on the following repositories:__

[`rosduct`](#rosduct)
, [`persistent_topics`](#persistent_topics)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`iliad_launch_system`](apt://ros-kinetic-iliad-launch-system): _The iliad_launch_system package_ | Marc Hanheide |  | BSD |
---

# iliad_execution
Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_execution.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_execution__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_execution__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_execution
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_execution.git
    version: master
```

__depends on the following repositories:__

[`strands_navigation`](#strands_navigation)
, [`strands_executive`](#strands_executive)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`iliad_topological`](apt://ros-kinetic-iliad-topological): _The iliad_topological package_ | marc |  | TODO |
| [`iliad_executive`](apt://ros-kinetic-iliad-executive): _The iliad_executive package_ | marc |  | TODO |
---

# iliad_human_perception
Source Code: https://gitsvn-nt.oru.se/iliad/software/iliad_human_perception.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_human_perception__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_human_perception__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_human_perception
    uri: https://gitsvn-nt.oru.se/iliad/software/iliad_human_perception.git
    version: master
```

__depends on the following repositories:__

[`spencer_people_tracking`](#spencer_people_tracking)
, [`oru_navigation`](#oru_navigation)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`iliad_human_perception_launch`](apt://ros-kinetic-iliad-human-perception-launch): _Launch files for human perception in ILIAD_ | Timm Linder |  | ILIAD-internal use only |
| [`iliad_leg_tracker`](apt://ros-kinetic-iliad-leg-tracker): _The iliad_leg_tracker package_ | Timm Linder |  | TODO |
---

# iliad_sandbox
Source Code: https://gitsvn-nt.oru.se/iliad/software/private_sandbox.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_sandbox__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_sandbox__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_sandbox
    uri: https://gitsvn-nt.oru.se/iliad/software/private_sandbox.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `iliad_sandbox`: _The iliad_sandbox package_ | marc |  | TODO |
---

# iliad_smp
Source Code: https://gitsvn-nt.oru.se/palmieri/iliad_smp.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smp__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smp__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_smp
    uri: https://gitsvn-nt.oru.se/palmieri/iliad_smp.git
    version: master
```

__depends on the following repositories:__

[`ompl_planners`](#ompl_planners)
, [`steering_functions`](#steering_functions)
, [`mod_ros`](#mod_ros)
, [`oru_navigation`](#oru_navigation)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`iliad_smp_global_planner`](apt://ros-kinetic-iliad-smp-global-planner): _The iliad_smp_global_planner package_ | Luigi.Palmieri |  | Proprietary |
---

# iliad_smu_package
Source Code: https://gitsvn-nt.oru.se/mazin_hamad/iliad_smu_package.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smu_package__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__iliad_smu_package__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: iliad_smu_package
    uri: https://gitsvn-nt.oru.se/mazin_hamad/iliad_smu_package.git
    version: master
```

__depends on the following repositories:__

[`spencer_people_tracking`](#spencer_people_tracking)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `smu_pkg`: _The smu_pkg package_ | Mazin Hamad |  | BSD |
---

# kmo_interfaces
Source Code: https://gitsvn-nt.oru.se/marc-hanheide/kmo_interfaces.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__kmo_interfaces__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__kmo_interfaces__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: kmo_interfaces
    uri: https://gitsvn-nt.oru.se/marc-hanheide/kmo_interfaces.git
    version: master
```

__depends on the following repositories:__

[`oru_navigation`](#oru_navigation)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`kmo_cpi_interface`](apt://ros-kinetic-kmo-cpi-interface): _The kmo_cpi_interface package, will use the CPI socket to communicate with the VMC500/CVC600 unit._ | Henrik Andreasson |  | BSD |
| [`kmo_fork_control`](apt://ros-kinetic-kmo-fork-control): _The kmo_fork_control package_ | Henrik Andreasson |  | TODO |
| [`kmo_navserver`](apt://ros-kinetic-kmo-navserver): _A ROS driver for the VMC500/CVC600 unit._ | Henrik Andreasson |  | BSD |
| [`vmc_navserver`](apt://ros-kinetic-vmc-navserver): _Old message types from the 'old' vmc_navserver package._ | Henrik Andreasson |  | BSD |
| [`sick_s3x`](apt://ros-kinetic-sick-s3x): _The sick_s3x package - origin from the university of Bonn. Don't recall why we have our own version_ | Henrik Andreasson |  | TODO |
---

# lcas_iliad
Source Code: https://github.com/LCAS/iliad.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lcas_iliad
    uri: https://github.com/LCAS/iliad.git
    version: master
```

__depends on the following repositories:__

[`gazebo_contact_monitor`](#gazebo_contact_monitor)
, [`oru_navigation`](#oru_navigation)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `iliad_base_simulation`: _Gazebo world configurations and simulated forklifts used in other packages._ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
| `iliad_oru_local_planner`: _Uses ROS local planners to perform local changes to orunav trajectories._ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
| `iliad_dynamic_constraints`: _Contains several works regarding local alterations of speeds or constraints. 
  dynamic_constraints_node.py captures trajectories from the execution node to the controller node and changes spatial and speed constraints. 
  QSR2constraints_node.py analyzes and plots in rviz current qtc state and publishes speed restrictions based on those.
  QTCplot.py forks QSR2constraints_node state calculus and plotting._ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
| `gazebo_plugin_actor_collision`: _Gazebo plugin based on actor_collisions example in gazebo repo.
    See
    https://bitbucket.org/osrf/gazebo/src/56a38a853d94a21529218f094786ac1ad3b398a6/examples/plugins/actor_collisions/?at=gazebo8_8.6.0_ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
| `iliad_citi_controller`: _cititruck driver for manual control_ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
---

# lcas_iliad_experiments
Source Code: https://github.com/LCAS/iliad_experimental.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad_experiments__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_iliad_experiments__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lcas_iliad_experiments
    uri: https://github.com/LCAS/iliad_experimental.git
    version: master
```

__depends on the following repositories:__

[`oru_navigation`](#oru_navigation)
, [`spencer_people_tracking`](#spencer_people_tracking)
, [`strands_perception_people`](#strands_perception_people)
, [`strands_qsr_lib`](#strands_qsr_lib)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `iliad_human_local_navigation`: _The iliad_human_local_navigation package_ | Tejas Parekh |  | TODO |
| `nav_simulation`: _Iliad simulations with different navigation stacks_ | Manuel |  | TODO |
| `gazebo_plugin_binary_contact`: _Gazebo  basic binary contact sensor._ | Manuel Fernandez-Carmona | Manuel Fernandez-Carmona | BSD |
| `constrain_maps`: _The constrain_maps package_ | mfernandezcarmona |  | TODO |
| `iliad_global_planner`: _A simple planner based on iliad_smp-planner that embeds iliad_smp into a ROS global Planner._ | Manuel F. Carmona |  | BSD |
| `taros19_experiments`: _Collection of launchers for TAROS19 experiments_ | Manuel |  | TODO |
| `hri_simulation`: _Simulations to test strands HRI navigation using spencer trackers on iliad_ | Manuel |  | TODO |
---

# lcas_nav_branch
Source Code: https://github.com/strands-project/navigation.git (branch: `han_dwa_only_kinetic`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_nav_branch__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_nav_branch__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lcas_nav_branch
    uri: https://github.com/strands-project/navigation.git
    version: han_dwa_only_kinetic
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`dwa_local_planner_constraint`](apt://ros-kinetic-dwa-local-planner-constraint): _This package provides an implementation of the Dynamic Window Approach to local robot navigation on a plane. Given a global plan to follow and a costmap, the local planner produces velocity commands to send to a mobile base. This package supports any robot who's footprint can be represented as a convex polygon or cicrle, and exposes its configuration as ROS parameters that can be set in a launch file. The parameters for this planner are also dynamically reconfigurable. This package's ROS wrapper adheres to the BaseLocalPlanner interface specified in the_ | Marc Hanheide | Eitan Marder-Eppstein, contradict@gmail.com | BSD |
---

# lcas_teaching
Source Code: https://github.com/LCAS/teaching.git (branch: `kinetic`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_teaching__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lcas_teaching__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lcas_teaching
    uri: https://github.com/LCAS/teaching.git
    version: kinetic
```

__depends on the following repositories:__

[`turtlebot_simulator`](#turtlebot_simulator)
, [`turtlebot_apps`](#turtlebot_apps)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`uol_turtlebot_common`](apt://ros-kinetic-uol-turtlebot-common): _The uol_turtlebot_common package_ | cdondrup |  | MIT |
| [`uol_turtlebot_simulator`](apt://ros-kinetic-uol-turtlebot-simulator): _The uol_turtlebot_simulator package_ | Christian Dondrup | Christian Dondrup | TODO |
| [`uol_rpi_tbot`](apt://ros-kinetic-uol-rpi-tbot): _The uol_rpi_tbot package_ | Marc Hanheide |  | MIT |
| [`uol_cmp3103m`](apt://ros-kinetic-uol-cmp3103m): _The uol_cmp3103m package_ | Marc Hanheide |  | MIT |
---

# libfranka_lcas
Source Code: https://github.com/LCAS/libfranka.git (branch: `0.5.0-aysnc`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfranka_lcas__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfranka_lcas__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: libfranka_lcas
    uri: https://github.com/LCAS/libfranka.git
    version: 0.5.0-aysnc
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `libfranka`: _libfranka is a C++ library for Franka Emika research robots_ | Marc Hanheide, Aravinda Srinivasan | Franka Emika GmbH | Apache 2.0 |
---

# libfreenect2
Source Code: https://github.com/LCAS/libfreenect2.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfreenect2__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__libfreenect2__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: libfreenect2
    uri: https://github.com/LCAS/libfreenect2.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`libfreenect2`](apt://ros-kinetic-libfreenect2): _libfreenect2 as a ros package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
---

# lidar_object_detection
Source Code: https://github.com/LCAS/lidar_object_detection_release.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lidar_object_detection__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lidar_object_detection__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lidar_object_detection
    uri: https://github.com/LCAS/lidar_object_detection_release.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`lidar_object_detection`](apt://ros-kinetic-lidar-object-detection): _Light-weight real-time high-accuracy point cloud clustering._ | Zhi Yan, Li Sun |  | BSD |
---

# lindimp
Source Code: https://github.com/LCAS/LindIMP.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lindimp__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__lindimp__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: lindimp
    uri: https://github.com/LCAS/LindIMP.git
    version: master
```

__depends on the following repositories:__

[`mongodb_store`](#mongodb_store)
, [`scitos_common`](#scitos_common)
, [`scitos_drivers`](#scitos_drivers)
, [`strands_webtools`](#strands_webtools)
, [`strands_navigation`](#strands_navigation)
, [`strands_ui`](#strands_ui)
, [`strands_hri`](#strands_hri)
, [`strands_executive`](#strands_executive)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `lindimp_control_ui`: _The lindimp_control_ui package_ | Marc Hanheide | Marc Hanheide | MIT |
| `describe_exhibit`: _The describe_exhibit package_ | fdelduchetto |  | MIT |
| `people_identification`: _The people_identification package_ | robpin |  | TODO, TODO |
| `lindimp_infremen`: _._ | Marc Hanheide | Tom Krajnik | MIT |
| `tasks_utils`: _A package for lindimp tasks utilities._ | fdelduchetto | fdelduchetto | MIT |
| `guided_tour`: _The guided_tour package_ | fdelduchetto |  | MIT |
| `lindimp_ui`: _The lindimp_ui package_ | robpin, Francesco Del Duchetto |  | TODO |
| `tour_guide_activation`: _The tour_guide_activation package_ | fdelduchetto |  | MIT |
| `face_detector`: _The face_detector package_ | robpin |  | TODO, TODO |
| `lindimp_roam_bringup`: _The lindimp_roam_bringup package_ | Marc Hanheide |  | MIT |
| `email_logger`: _The email_logger package_ | fdelduchetto |  | MIT |
| `robust_charging`: _The robust_charging package_ | fdelduchetto |  | MIT |
| `lindimp_museum_content`: _The lindimp_museum_content package_ | Francesco Del Duchetto |  | TODO |
| `lindimp_navigation`: _The lindimp_navigation package_ | Francesco Del Duchetto |  | TODO |
| `lindimp_fulfillments`: _The lindimp_fulfilments package_ | marc, Francesco Del Duchetto |  | TODO |
| `goto_and_describe`: _The goto_and_describe package_ | fdelduchetto |  | MIT |
| `lindimp_stt`: _The speech-to-text package_ | Francesco Del Duchetto |  | TODO |
| `lindimp_bringup`: _The lindimp_bringup package_ | Marc Hanheide, Francesco Del Duchetto |  | TODO |
| `lindimp_logging`: _The lindimp_logging package_ | cdondrup |  | MIT |
| `roam_task`: _The roam_task package_ | Marc Hanheide |  | MIT |
| `scitos_virtual_bumper`: _Puts robot on free run whenever pushed_ | gestom | gestom | WTFPL |
| `image_tracker`: _The image_tracker package_ | robpin |  | TODO, TODO |
---

# mapping_msgs
Source Code: https://gitsvn-nt.oru.se/iliad/software/mapping_msgs.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mapping_msgs__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mapping_msgs__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: mapping_msgs
    uri: https://gitsvn-nt.oru.se/iliad/software/mapping_msgs.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `mapping_msgs`: _The ILIAD mapping_msgs package_ | Martin Magnusson |  | TODO |
---

# marvelmind_nav_lcas
Source Code: https://github.com/LCAS/ros_marvelmind_package.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__marvelmind_nav_lcas__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__marvelmind_nav_lcas__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: marvelmind_nav_lcas
    uri: https://github.com/LCAS/ros_marvelmind_package.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`marvelmind_nav`](apt://ros-kinetic-marvelmind-nav): _Marvelmind local navigation system_ | Marc Hanheide | smoker77 | BSD |
---

# mod_ros
Source Code: https://github.com/ksatyaki/mod_ros.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mod_ros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mod_ros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: mod_ros
    uri: https://github.com/ksatyaki/mod_ros.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`gmmtmap_ros`](apt://ros-kinetic-gmmtmap-ros): _Implementation of GMMT-maps and ros interfaces_ | Chittaranjan Swaminathan |  | LGPLv3 |
| [`cliffmap_rviz_plugin`](apt://ros-kinetic-cliffmap-rviz-plugin): _Provides an RViz plugin for cliffmaps_ | Chittaranjan Srinivas Swaminathan |  | LGPLv3 |
| [`cliffmap_ros`](apt://ros-kinetic-cliffmap-ros): _The cliffmap_ros package_ | Chittaranjan Srinivas Swaminathan |  | LGPLv3 |
| [`stefmap_ros`](apt://ros-kinetic-stefmap-ros): _The stefmap_ros package_ | sergi |  | TODO |
| [`stefmap_rviz_plugin`](apt://ros-kinetic-stefmap-rviz-plugin): _Provides an RViz plugin for stefmaps_ | Chittaranjan Srinivas Swaminathan |  | LGPLv3 |
| [`gmmtmap_rviz_plugin`](apt://ros-kinetic-gmmtmap-rviz-plugin): _Provides an RViz plugin for GMMT-maps_ | Chittaranjan Srinivas Swaminathan |  | LGPLv3 |
| [`pedsim_scenarios`](apt://ros-kinetic-pedsim-scenarios): _Some simulation scenarios for pedsim_ | Chittaranjan Swaminathan |  | LGPLv3 |
---

# mongodb_store
Source Code: https://github.com/strands-project/mongodb_store.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mongodb_store__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__mongodb_store__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: mongodb_store
    uri: https://github.com/strands-project/mongodb_store.git
    version: kinetic-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`mongodb_store_msgs`](apt://ros-kinetic-mongodb-store-msgs): _The mongodb_store_msgs package_ | Nick Hawes | Nick Hawes | MIT |
| [`libmongocxx_ros`](apt://ros-kinetic-libmongocxx-ros): _A wrapper for the libmongocxx for mongodb_store_ | Marc Hanheide |  | Apache |
| [`mongodb_store`](apt://ros-kinetic-mongodb-store): _A package to support MongoDB-based storage and analysis for data from a ROS system, eg. saved messages, configurations etc_ | Nick Hawes | Chris Burbridge, Nick Hawes | MIT |
| [`mongodb_log`](apt://ros-kinetic-mongodb-log): _The mongodb_log package_ | Marc Hanheide | Tim Niemueller | GPLv2 |
---

# ncnr_uol
Source Code: https://github.com/LCAS/ncnr.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ncnr_uol__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ncnr_uol__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ncnr_uol
    uri: https://github.com/LCAS/ncnr.git
    version: master
- git:
    local-name: libfranka_lcas
    uri: https://github.com/LCAS/libfranka.git
    version: 0.5.0-aysnc
- git:
    local-name: rasberry
    uri: https://github.com/LCAS/RASberry.git
    version: master
```

__depends on the following repositories:__

[`depth_sensors`](#depth_sensors)
, [`thorvald`](#thorvald)
, [`libfranka_lcas`](#libfranka_lcas)
, [`velodyne_simulator8`](#velodyne_simulator8)
, [`tradr_uol`](#tradr_uol)
, [`rasberry`](#rasberry)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `sl_lcas`: _The sl_lcas package_ | Marc Hanheide |  | TODO |
| `ncnr_navigation`: _The ncnr_navigation package_ | Marc Hanheide, Riccardo Polvara | Marc Hanheide, Riccardo Polvara | MIT |
| `ncnr_gazebo`: _The ncnr_gazebo package_ | Marc Hanheide, Riccardo Polvara | Marc Hanheide, Riccardo Polvara | MIT |
| `ncnr_description`: _The ncnr_description package_ | Marc Hanheide, Riccardo Polvara | Marc Hanheide, Riccardo Polvara | MIT |
| `ncnr_logging`: _The ncnr_logging package_ | Riccardo Polvara |  | MIT |
---

# ndt_core
Source Code: https://gitsvn-nt.oru.se/software/ndt_core.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_core__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_core__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ndt_core
    uri: https://gitsvn-nt.oru.se/software/ndt_core.git
    version: master
```

__depends on the following repositories:__

[`velodyne_oru`](#velodyne_oru)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ndt_map`](apt://ros-kinetic-ndt-map): _Contains the definitions of the 3D Normal Distributions Transform data structures, used for mapping, registration, etc._ | Todor Stoyanov, Henrik Andreasson, Martin Magnusson, Tomasz Kucner | Todor Stoyanov, Jari Saarinen, Henrik Andreasson | CC BY-SA 4.0 |
| [`ndt_generic`](apt://ros-kinetic-ndt-generic): _The ndt_generic package_ | Henrik Andreasson, Todor Stoyanov | Henrik Andreasson | CC BY-SA 4.0 |
| [`ndt_rviz`](apt://ros-kinetic-ndt-rviz): _The ndt_rviz package_ | Tomasz Kucner, Todor Stoyanov | Tomasz Kucner | CC BY-SA 4.0 |
| [`ndt_core`](apt://ros-kinetic-ndt-core): _The ndt_core package_ | Tomasz Kucner, Henrik Andreasson, Todor Stoyanov, Martin Magnusson | Henrik Andreasson, Todor Stoyanov, Jari Saarinen, Tomasz Kucner | CC BY-SA 4.0 |
| [`ndt_visualisation`](apt://ros-kinetic-ndt-visualisation): _Contains classes for creating an ndt visualization window. Initial implementation on top of mrpt._ | Henrik Andreasson, Todor Stoyanov | Henrik Andreasson, Todor Stoyanov | CC BY-SA 4.0 |
| [`ndt_registration`](apt://ros-kinetic-ndt-registration): _Contains a new implementation of 3D NDT registration. Used to find the relative positions of two point clouds._ | Todor Stoyanov, Henrik Andreasson, Martin Magnusson | Todor Stoyanov, Jari Saarinen, Henrik Andreasson | CC BY-SA 4.0 |
---

# ndt_tools
Source Code: https://gitsvn-nt.oru.se/software/ndt_tools.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_tools__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ndt_tools__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ndt_tools
    uri: https://gitsvn-nt.oru.se/software/ndt_tools.git
    version: master
```

__depends on the following repositories:__

[`velodyne_oru`](#velodyne_oru)
, [`ndt_core`](#ndt_core)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ndt_fuser`](apt://ros-kinetic-ndt-fuser): _ndt_fuser_ | Todor Stoyanov, Henrik Andreasson, Tomasz Kucner, Malcolm Mielle, Daniel Adolfsson | Todor Stoyanov, Jari Saarinen, Henrik Andreasson | CC BY-SA 4.0 |
| [`ndt_localization`](apt://ros-kinetic-ndt-localization): _The ndt_localization package_ | Tomasz Kucner, Todor Stoyanov | Tomasz Kucner | CC BY-SA 4.0 |
| [`ndt_tools`](apt://ros-kinetic-ndt-tools): _The ndt_tools package_ | Tomasz Kucner, Henrik Andreasson, Todor Stoyanov, Martin Magnusson | Henrik Andreasson, Todor Stoyanov, Jari Saarinen, Tomasz Kucner | CC BY-SA 4.0 |
| [`ndt_feature_finder`](apt://ros-kinetic-ndt-feature-finder): _The ndt_feature_finder package_ | MalcolmMielle | MalcolmMielle | CC BY-SA 4.0 |
| [`ndt_offline`](apt://ros-kinetic-ndt-offline): _The ndt_offline package_ | Henrik Andreasson, Todor Stoyanov | Henrik Andreasson | CC BY-SA 4.0 |
---

# ompl_planners
Source Code: https://github.com/ksatyaki/ompl_planners.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ompl_planners__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ompl_planners__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ompl_planners
    uri: https://github.com/ksatyaki/ompl_planners.git
    version: master
```

__depends on the following repositories:__

[`mod_ros`](#mod_ros)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ompl_planners_ros`](apt://ros-kinetic-ompl-planners-ros): _The ompl_planners_ros package_ | Chittaranjan Srinivas Swaminathan |  | LGPLv3 |
| [`ompl_mod_objectives`](apt://ros-kinetic-ompl-mod-objectives): _This package defines optimization objectives for planning over Maps of Dynamics_ | Chittaranjan Swaminathan | Chittaranjan Swaminathan | LGPLv3 |
---

# openni_wrapper
Source Code: None (branch: `master`)


__`rosinstall` definition:__

```
- git:
    local-name: openni_wrapper
    uri: None
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`openni_wrapper`](apt://ros-kinetic-openni-wrapper): _The openniWrapper package_ | Rares Ambrus |  | Apache License Version 2.0 |
---

# optis_drivers
Source Code: https://github.com/LCAS/optris_drivers.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__optis_drivers__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__optis_drivers__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: optis_drivers
    uri: https://github.com/LCAS/optris_drivers.git
    version: kinetic-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`optris_drivers`](apt://ros-kinetic-optris-drivers): _ROS nodes wrapping the binary driver for Optris thermal imager devices._ | Marc Hanheide | Stefan May (Nuremberg Institute of Technology Georg Simon Ohm - www.th-nuernberg.de), 64-Bit platform supported by Fraunhofer IPA (www.ipa.fraunhofer.de), Support for ROS hydro migration by Christopher-Eyk Hrabia (DAI-Labor, Technische Universität Berlin) | BSD |
---

# oru_navigation
Source Code: https://github.com/OrebroUniversity/navigation_oru-release.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__oru_navigation__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__oru_navigation__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: oru_navigation
    uri: https://github.com/OrebroUniversity/navigation_oru-release.git
    version: master
```

__depends on the following repositories:__

[`velodyne_simulator8`](#velodyne_simulator8)
, [`depth_sensors`](#depth_sensors)
, [`acado`](#acado)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`orunav_constraint_extract`](apt://ros-kinetic-orunav-constraint-extract): _The orunav_constraint_extract package_ | Henrik Andreasson |  | TODO |
| [`cititruck_description`](apt://ros-kinetic-cititruck-description): _The cititruck_description package_ | Henrik Andreasson |  | TODO |
| [`orunav_params`](apt://ros-kinetic-orunav-params): _The orunav_params package_ | Henrik Andreasson |  | TODO |
| [`orunav_msgs`](apt://ros-kinetic-orunav-msgs): _The orunav_msgs package_ | Henrik Andreasson, Federico Pecora |  | TODO |
| [`orunav_debug`](apt://ros-kinetic-orunav-debug): _The orunav_debug package_ | Henrik Andreasson |  | TODO |
| [`orunav_motion_planner`](apt://ros-kinetic-orunav-motion-planner): _The orunav_motion_planner package, the core was developped by Marcello Cirillo_ | Henrik Andreasson |  | TODO |
| [`orunav_launch`](apt://ros-kinetic-orunav-launch): _The orunav_launch package_ | Henrik Andreasson |  | TODO |
| [`orunav_conversions`](apt://ros-kinetic-orunav-conversions): _The orunav_conversions package_ | Henrik Andreasson |  | TODO |
| [`orunav_pallet_detection_sdf`](apt://ros-kinetic-orunav-pallet-detection-sdf): _The orunav_pallet_detection_sdf package, based on the SDF implementation by Daniel Canelhas_ | Henrik Andreasson |  | TODO |
| [`orunav_trajectory_processor`](apt://ros-kinetic-orunav-trajectory-processor): _The orunav_trajectory_processor package_ | Henrik Andreasson |  | TODO |
| [`orunav_path_pool`](apt://ros-kinetic-orunav-path-pool): _The orunav_path_pool package - utilize .wef files (file format that the drawing layout tool exports) - see the README.txt_ | Henrik Andreasson |  | TODO |
| [`gazebo_plugins_oru`](apt://ros-kinetic-gazebo-plugins-oru): _The gazebo_plugins_oru package_ | Henrik Andreasson |  | TODO |
| [`orunav_geometry`](apt://ros-kinetic-orunav-geometry): _The orunav_geometry package_ | Henrik Andreasson |  | TODO |
| [`orunav_rviz`](apt://ros-kinetic-orunav-rviz): _The orunav_rviz package_ | Henrik Andreasson |  | TODO |
| [`navigation_oru`](apt://ros-kinetic-navigation-oru): _The navigation_oru package, AASS, Orebro University_ | Henrik Andreasson | Henrik Andreasson, Federico Pecora, Todor Stoyanov, Marcello Cirillo, Daniel Canelhas, Alexander Sherikov, Dimitar Dimitrov | TODO |
| [`orunav_rosbag_tools`](apt://ros-kinetic-orunav-rosbag-tools): _The orunav_rosbag_tools package_ | Henrik Andreasson |  | TODO |
| [`orunav_mpc`](apt://ros-kinetic-orunav-mpc): _The orunav_mpc package, originally implemented by Alexander Sherikov_ | Henrik Andreasson |  | TODO |
| [`gazebo_models_oru`](apt://ros-kinetic-gazebo-models-oru): _gazebo_models_oru_ | Henrik Andreasson |  | TODO |
| [`cititruck_teleop`](apt://ros-kinetic-cititruck-teleop): _The cititruck_teleop package_ | Henrik Andreasson |  | TODO |
| [`orunav_node_utils`](apt://ros-kinetic-orunav-node-utils): _The orunav_node_utils package_ | Henrik Andreasson |  | TODO |
| [`gazebo_worlds_oru`](apt://ros-kinetic-gazebo-worlds-oru): _The gazebo_worlds_oru package_ | Henrik Andreasson |  | TODO |
| [`euro_pallet`](apt://ros-kinetic-euro-pallet): _The euro_pallet package_ | Henrik Andreasson |  | TODO |
| [`orunav_path_smoother`](apt://ros-kinetic-orunav-path-smoother): _The orunav_path_smoother package_ | Henrik Andreasson |  | TODO |
| [`orunav_coordinator_fake`](apt://ros-kinetic-orunav-coordinator-fake): _The orunav_coordinator_fake package_ | Henrik Andreasson |  | TODO |
| [`orunav_generic`](apt://ros-kinetic-orunav-generic): _The orunav_generic package_ | Henrik Andreasson |  | TODO |
| [`orunav_vehicle_execution`](apt://ros-kinetic-orunav-vehicle-execution): _The orunav_vehicle_execution package_ | Henrik Andreasson, Federico Pecora |  | TODO |
| [`orunav_fork_control`](apt://ros-kinetic-orunav-fork-control): _The orunav_fork_control package_ | Henrik Andreasson |  | TODO |
| [`cititruck_gazebo`](apt://ros-kinetic-cititruck-gazebo): _The cititruck_gazebo package_ | Henrik Andreasson |  | TODO |
---

# ouster
Source Code: https://github.com/LCAS/ouster_example.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ouster__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ouster__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ouster
    uri: https://github.com/LCAS/ouster_example.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ouster_client`](apt://ros-kinetic-ouster-client): _The os1_client package_ | Serhan Cosar |  | BSD |
| [`ouster_ros`](apt://ros-kinetic-ouster-ros): _OS1 example ROS client_ | Serhan Cosar |  | BSD |
---

# pcl_catkin_c11
Source Code: https://github.com/LCAS/pcl_catkin.git (branch: `lcas_c11`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_catkin_c11__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_catkin_c11__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: pcl_catkin_c11
    uri: https://github.com/LCAS/pcl_catkin.git
    version: lcas_c11
```

__depends on the following repositories:__

[`catkin_simple`](#catkin_simple)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`pcl_catkin_c11`](apt://ros-kinetic-pcl-catkin-c11): _A catkin wrapper of the Point Cloud Library (PCL)._ | Marc Hanheide | Fadri Furrer | New BSD |
---

# pcl_conversions_c11
Source Code: None (branch: `master`)


__`rosinstall` definition:__

```
- git:
    local-name: pcl_conversions_c11
    uri: None
    version: master
```

__depends on the following repositories:__

[`pcl_catkin_c11`](#pcl_catkin_c11)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`pcl_conversions_c11`](apt://ros-kinetic-pcl-conversions-c11): _Provides conversions from PCL data types and ROS message types_ | Marc Hanheide | William Woodall | BSD |
---

# pcl_detector
Source Code: https://github.com/LCAS/pcl_detector.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_detector__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pcl_detector__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: pcl_detector
    uri: https://github.com/LCAS/pcl_detector.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`object3d_detector`](apt://ros-kinetic-object3d-detector): _3D object detection in scenes scanned by 3D LiDAR._ | Marc Hanheide | Zhi Yan | BSD |
---

# people_detection
Source Code: https://github.com/LCAS/people_detection.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__people_detection__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__people_detection__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: people_detection
    uri: https://github.com/LCAS/people_detection.git
    version: kinetic-devel
- git:
    local-name: lindimp
    uri: https://github.com/LCAS/LindIMP.git
    version: master
```

__depends on the following repositories:__

[`lindimp`](#lindimp)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`face_detector`](apt://ros-kinetic-face-detector): _Face detection in images._ | Marc Hanheide | Caroline Pantofaru | BSD |
| [`people_msgs`](apt://ros-kinetic-people-msgs): _Messages used by nodes in the people stack._ | Marc Hanheide | Caroline Pantofaru | BSD |
| [`leg_detector`](apt://ros-kinetic-leg-detector): _Leg Detector using a machine learning approach to find leg-like patterns of laser scanner readings._ | Marc Hanheide | Caroline Pantofaru | BSD |
| [`people_tracking_filter`](apt://ros-kinetic-people-tracking-filter): _A collection of filtering tools for tracking people's locations_ | Marc Hanheide | Caroline Pantofaru | BSD |
| [`people`](apt://ros-kinetic-people): _The people stack holds algorithms for perceiving people from a number of sensors._ | Marc Hanheide | Caroline Pantofaru | BSD |
---

# perception_pcl_c11
Source Code: None (branch: `master`)


__`rosinstall` definition:__

```
- git:
    local-name: perception_pcl_c11
    uri: None
    version: master
```

__depends on the following repositories:__

[`pcl_catkin_c11`](#pcl_catkin_c11)
, [`pcl_conversions_c11`](#pcl_conversions_c11)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`pcl_ros_c11`](apt://ros-kinetic-pcl-ros-c11): _PCL (Point Cloud Library) ROS interface stack. PCL-ROS is the preferred bridge for 3D applications involving n-D Point Clouds and 3D geometry processing in ROS._ | Marc Hanheide | Open Perception, Julius Kammerl, William Woodall | BSD |
| [`perception_pcl_c11`](apt://ros-kinetic-perception-pcl-c11): _PCL (Point Cloud Library) ROS interface stack. PCL-ROS is the preferred bridge for 3D applications involving n-D Point Clouds and 3D geometry processing in ROS._ | Marc Hanheide | Open Perception, William Woodall, Julius Kammerl | BSD |
---

# persistent_topics
Source Code: https://github.com/marc-hanheide/persistent_topics.git (branch: `develop`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__persistent_topics__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__persistent_topics__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: persistent_topics
    uri: https://github.com/marc-hanheide/persistent_topics.git
    version: develop
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`persistent_topics`](apt://ros-kinetic-persistent-topics): _Persists the contents of specific latched topics between roscore invocations_ | Marc Hanheide | Benjamin Pelletier | MIT |
---

# pnp_ros
Source Code: https://github.com/marc-hanheide/PetriNetPlans.git (branch: `catkinised`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pnp_ros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__pnp_ros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: pnp_ros
    uri: https://github.com/marc-hanheide/PetriNetPlans.git
    version: catkinised
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `pnp_ros`: _The PNP ros package_ | Marc Hanheide | Luca Iocchi, Julia Nitsch | BSD |
| `pnpgen`: _The PNPgen package_ | Marc Hanheide | Luca Iocchi | BSD |
| `tug_example_pnp_server`: _The tug_example_pnp_server package_ | jnitsch | Luca Iocchi | TODO |
| `tug_example_msgs`: _The tug_example_msgs package_ | jnitsch | Luca Iocchi | TODO |
| `pnp`: _The PNP package_ | Marc Hanheide | Luca Iocchi | BSD |
| `rp_action_msgs`: _The rp_action_msgs package_ | Marc Hanheide | Luca Iocchi, Julia Nitsch | BSD |
| `tug_example_actions`: _The tug_example_actions package_ | jnitsch | Luca Iocchi | TODO |
| `rp_action`: _The rp_action package_ | Marc Hanheide | Luca Iocchi, Julia Nitsch | BSD |
| `jarp`: _The JARP package_ | Marc Hanheide |  | GPLv2 |
| `pnp_rosplan`: _The PNP-ROSPlan package_ | valerio |  | TODO |
| `pnp_msgs`: _The pnp_msgs package_ | Marc Hanheide | Luca Iocchi, Julia Nitsch | BSD |
---

# rasberry
Source Code: https://github.com/LCAS/RASberry.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rasberry__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rasberry__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: rasberry
    uri: https://github.com/LCAS/RASberry.git
    version: master
```

__depends on the following repositories:__

[`um7`](#um7)
, [`rosduct`](#rosduct)
, [`mongodb_store`](#mongodb_store)
, [`gazebo_contact_monitor`](#gazebo_contact_monitor)
, [`slackeros`](#slackeros)
, [`persistent_topics`](#persistent_topics)
, [`thorvald`](#thorvald)
, [`rosbridge_suite_lcas`](#rosbridge_suite_lcas)
, [`strands_navigation`](#strands_navigation)
, [`strands_perception_people`](#strands_perception_people)
, [`sentor`](#sentor)
, [`marvelmind_nav_lcas`](#marvelmind_nav_lcas)
, [`strands_executive`](#strands_executive)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `rasberry_optimise`: _The rasberry_optimise package_ | adam |  | TODO |
| `polytunnel_navigation_actions`: _The polytunnel_navigation_actions package_ | Jaime Pulido Fentanes |  | MIT |
| `rasberry_topological_utils`: _The rasberry_topological_utils package_ | Adam Binch |  | TODO |
| `rasberry_des`: _The rasberry_des package_ | gpdas | gpdas | TODO |
| `rasberry_people_perception`: _The rasberry_people_perception package_ | vicky |  | TODO |
| `rasberry_navigation`: _The rasberry_navigation package_ | Marc Hanheide |  | MIT |
| `rasberry_gazebo`: _The rasberry_gazebo package_ | Marc Hanheide | Marc Hanheide, Adam Binch, Jaime Pulido Fentanes | MIT |
| `rasberry_han`: _This packages provides some people aware navigation nodes_ | Jose Mayoral |  | MIT |
| `rasberry_compliance`: _The rasberry_compliance package_ | pratik |  | TODO |
| `rasberry_move_base`: _The rasberry_move_base package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| `toc`: _The toc package_ | Marc Hanheide |  | MIT |
| `rasberry_uv`: _The rasberry_uv package_ | marc-hanheide | gpdas | TODO |
| `rasberry_bringup`: _The rasberry_bringup package_ | Marc Hanheide | Marc Hanheide, gpdas | MIT |
| `rasberry_coordination`: _The rasberry_coordination package_ | marc | gpdas | TODO |
| `rasberry`: _The rasberry package_ | Marc Hanheide |  | TODO |
---

# realsense_ros
Source Code: https://github.com/LCAS/realsense.git (branch: `development`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__realsense_ros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__realsense_ros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: realsense_ros
    uri: https://github.com/LCAS/realsense.git
    version: development
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`ddynamic_reconfigure`](apt://ros-kinetic-ddynamic-reconfigure): _The ddynamic_reconfigure package_ | Raymond Kirk | Noam Dori | BSD |
| [`realsense2_camera`](apt://ros-kinetic-realsense2-camera): _RealSense Camera package allowing access to Intel 3D D400 cameras_ | Raymond Kirk | Sergey Dorodnicov, Doron Hirshberg | Apache 2.0 |
---

# rgbd_gpu_detector
Source Code: https://gitsvn-nt.oru.se/linder/rgbd_gpu_detector.git (branch: `iliad-master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rgbd_gpu_detector__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rgbd_gpu_detector__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: rgbd_gpu_detector
    uri: https://gitsvn-nt.oru.se/linder/rgbd_gpu_detector.git
    version: iliad-master
```

__depends on the following repositories:__

[`spencer_people_tracking`](#spencer_people_tracking)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`rgbd_gpu_person_detector`](apt://ros-kinetic-rgbd-gpu-person-detector): _GPU-accelerated person detector for RGB-D sensors_ | Linder Timm (CR/AER) |  | Proprietary |
---

# robomongo_ros
Source Code: https://github.com/strands-project/robomongo.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robomongo_ros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robomongo_ros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: robomongo_ros
    uri: https://github.com/strands-project/robomongo.git
    version: master
```

__depends on the following repositories:__

[`mongodb_store`](#mongodb_store)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `robomongo`: _Robomongo Interface for MongoDB with support for visualizing serialized ROS messages_ | Nils Bore |  | BSD |
---

# robot_blockly
Source Code: https://github.com/LCAS/robot_blockly.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robot_blockly__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__robot_blockly__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: robot_blockly
    uri: https://github.com/LCAS/robot_blockly.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`robot_blockly`](apt://ros-kinetic-robot-blockly): _A ROS package that simplifies robot interaction using web interfaces_ | Marc Hanheide, Paul Baxter | Marc Hanheide, Paul Baxter, Alejandro Hernández Cordero, Víctor Mayoral Vilches | GPLv3 |
---

# ros_web_apis
Source Code: https://github.com/LCAS/ros_web_apis.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ros_web_apis__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__ros_web_apis__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: ros_web_apis
    uri: https://github.com/LCAS/ros_web_apis.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `ms_face_api`: _The ms_face_api package_ | Marc Hanheide | Marc Hanheide, Xuan Hu | MIT |
---

# rosbridge_suite_lcas
Source Code: https://github.com/LCAS/rosbridge_suite.git (branch: `develop`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosbridge_suite_lcas__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosbridge_suite_lcas__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: rosbridge_suite_lcas
    uri: https://github.com/LCAS/rosbridge_suite.git
    version: develop
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`rosbridge_suite`](apt://ros-kinetic-rosbridge-suite): _Rosbridge provides a JSON API to ROS functionality for non-ROS programs. There are a variety of front ends that interface with rosbridge, including a WebSocket server for web browsers to interact with. Rosbridge_suite is a meta-package containing rosbridge, various front end packages for rosbridge like a WebSocket package, and helper packages._ | Marc Hanheide, Marc Hanheide | Jonathan Mace | BSD |
| [`rosbridge_library`](apt://ros-kinetic-rosbridge-library): _The core rosbridge package, repsonsible for interpreting JSON andperforming the appropriate ROS action, like subscribe, publish, call service, and interact with params._ | Marc Hanheide, Marc Hanheide | Jonathan Mace | BSD |
| [`rosbridge_server`](apt://ros-kinetic-rosbridge-server): _A WebSocket interface to rosbridge._ | Marc Hanheide, Marc Hanheide | Jonathan Mace | BSD |
| [`rosbridge_msgs`](apt://ros-kinetic-rosbridge-msgs): _Package containing message files_ | Marc Hanheide | Hans-Joachim Krauch | BSD |
| [`rosapi`](apt://ros-kinetic-rosapi): _Provides service calls for getting ros meta-information, like list of topics, services, params, etc._ | Marc Hanheide, Marc Hanheide | Jonathan Mace | BSD |
---

# rosduct
Source Code: https://github.com/LCAS/rosduct.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosduct__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__rosduct__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: rosduct
    uri: https://github.com/LCAS/rosduct.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`rosduct`](apt://ros-kinetic-rosduct): _ROSduct, the duct of ROS messages. ROSduct acts as a proxy to expose ROS topics, services and parameters from a remote roscore into a local roscore via the [rosbridge protocol](https://github.com/RobotWebTools/rosbridge_suite/blob/develop/ROSBRIDGE_PROTOCOL.md)._ | Marc Hanheide | Sammy Pfeiffer | BSD |
---

# sandbox
Source Code: https://github.com/LCAS/sandbox.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sandbox__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sandbox__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: sandbox
    uri: https://github.com/LCAS/sandbox.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`catkin_test_pkg`](apt://ros-kinetic-catkin-test-pkg): _The catkin_test_pkg package_ | marc |  | TODO |
---

# scitos_2d_navigation
Source Code: https://github.com/strands-project/scitos_2d_navigation.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_2d_navigation__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_2d_navigation__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: scitos_2d_navigation
    uri: https://github.com/strands-project/scitos_2d_navigation.git
    version: hydro-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `scitos_2d_navigation`: _This package contains components for using the ROS move base together
    with the Scitos G5 robot._ | nbore | Nils Bore, Bruno Lacerda | BSD |
---

# scitos_apps
Source Code: https://github.com/strands-project/scitos_apps.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_apps__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_apps__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: scitos_apps
    uri: https://github.com/strands-project/scitos_apps.git
    version: hydro-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`mongodb_store`](#mongodb_store)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`scitos_teleop`](apt://ros-kinetic-scitos-teleop): _The scitos teleoperation package_ | Christian Dondrup | Nick Hawes, Christian Dondrup | MIT |
| [`scitos_touch`](apt://ros-kinetic-scitos-touch): _Package containing nodes to meant to run on the touch screen of a Scitos A5 robot._ | Christian Dondrup | Christian Dondrup | MIT |
| [`scitos_dashboard`](apt://ros-kinetic-scitos-dashboard): _The scitos_dashboard package providing and rqt interface for the scitos robot._ | chris burbridge | chris burbridge | GPL |
| [`scitos_apps`](apt://ros-kinetic-scitos-apps): _The scitos_apps metapackage_ | Christian Dondrup | Christian Dondrup | MIT |
| [`scitos_cmd_vel_mux`](apt://ros-kinetic-scitos-cmd-vel-mux): _Launch and config files for the yocs_cmd_vel_mux tailored to the scitos A5 robot._ | Christian Dondrup | Christian Dondrup | MIT |
| [`ptu_follow_frame`](apt://ros-kinetic-ptu-follow-frame): _The ptu_follow_frame package provides a node that keeps the PTU targeted at the origin of a given frame._ | Chris Burbridge | Chris Burbridge | BSD |
| [`scitos_ptu`](apt://ros-kinetic-scitos-ptu): _The scitos_ptu package_ | Christian Dondrup |  | MIT |
| [`scitos_docking`](apt://ros-kinetic-scitos-docking): _The charging package providing a visual charging action service for the scitos robot._ | gestom | gestom | MIT |
| [`scitos_virtual_bumper`](apt://ros-kinetic-scitos-virtual-bumper): _Puts robot on free run whenever pushed_ | gestom | gestom | WTFPL |
---

# scitos_common
Source Code: https://github.com/strands-project/scitos_common.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_common__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_common__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: scitos_common
    uri: https://github.com/strands-project/scitos_common.git
    version: indigo-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`scitos_common`](apt://ros-kinetic-scitos-common): _This package contains robot-specific definitions of the SCITOS robot such as the URDF description of the robot's kinematics and dynamics and 3D models of robot components._ | Lars Kunze | Lars Kunze, Nils Bore | BSD |
| [`scitos_description`](apt://ros-kinetic-scitos-description): _The scitos_description package contains the description (mechanical, kinematic, visual, etc.) of the SCITOS robot._ | Lars Kunze | Lars Kunze, Nils Bore | BSD |
| [`scitos_msgs`](apt://ros-kinetic-scitos-msgs): _Messages for the Scitos-G5 using the MIRA framework._ | cburbridge | cburbridge, Tom Krajnik | MIT |
---

# scitos_drivers
Source Code: https://github.com/strands-project/scitos_drivers.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_drivers__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__scitos_drivers__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: scitos_drivers
    uri: https://github.com/strands-project/scitos_drivers.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`sicks300`](#sicks300)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`flir_pantilt_d46`](apt://ros-kinetic-flir-pantilt-d46): _Driver for the FLIR ptu46 pan/tilt, forked from wu_robotics, which was forked from player._ | Marc Hanheide | Erik Karulf, David V. Lu!!, Chris Burbridge | GPL |
| [`scitos_pc_monitor`](apt://ros-kinetic-scitos-pc-monitor): _Monitors the SCITOS embedded PC, ouputs diagnostics messages._ | Marc Hanheide | Marc Hanheide | MIT |
| [`scitos_mira`](apt://ros-kinetic-scitos-mira): _Driver for Scitos-G5 using the MIRA framework._ | Marc Hanheide | Marc Hanheide, Tom Krajnik | GPL |
| [`scitos_drivers`](apt://ros-kinetic-scitos-drivers): _Driver for Scitos-G5 using the MIRA framework. Includes drivers for other typical Scitos Hardware, eg laser scanner._ | Marc Hanheide | Marc Hanheide | GPL |
| [`scitos_bringup`](apt://ros-kinetic-scitos-bringup): _The scitos_bringup package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
---

# sentor
Source Code: https://github.com/LCAS/sentor.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sentor__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sentor__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: sentor
    uri: https://github.com/LCAS/sentor.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`sentor`](apt://ros-kinetic-sentor): _The sentor package, to check that sensor messages get published_ | Francesco Del Duchetto, Marc Hanheide | Francesco Del Duchetto | MIT |
---

# sicks300
Source Code: https://github.com/strands-project/sicks300.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sicks300__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__sicks300__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: sicks300
    uri: https://github.com/strands-project/sicks300.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`sicks300`](apt://ros-kinetic-sicks300): _Driver for the SICK S300 Professional laser scanner. ROS package for reading continuous data output of the SICK S300 Professional laser scanner via RS-422. Note that it supports both the old (v.1.02) and the new (v.1.03) protocol. Please note that this is an extension of the original "fuerte" driver that was developed by the Autonomous Intelligent Systems Department at Bonn University._ | Marc Hanheide | Dimitri Bohlender | GPL |
---

# slackeros
Source Code: https://github.com/marc-hanheide/slackeros.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__slackeros__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__slackeros__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: slackeros
    uri: https://github.com/marc-hanheide/slackeros.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`slackeros`](apt://ros-kinetic-slackeros): _The slackeros package_ | Marc Hanheide |  | MIT |
---

# spencer_people_tracking
Source Code: https://github.com/LCAS/spencer_people_tracking.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spencer_people_tracking__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spencer_people_tracking__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: spencer_people_tracking
    uri: https://github.com/LCAS/spencer_people_tracking.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`spencer_perception_mocks`](apt://ros-kinetic-spencer-perception-mocks): _Perception Mock components for SPENCER_ | Dr. Mock |  | BSD |
| [`spencer_control_msgs`](apt://ros-kinetic-spencer-control-msgs): _Messages used for controlling the SPENCER robot platform._ | Timm Linder | Timm Linder | BSD |
| [`spencer_tracking_utils`](apt://ros-kinetic-spencer-tracking-utils): _Utilities for filtering spencer_tracking_msgs/TrackedPersons output of a person tracker_ | Timm Linder |  | BSD |
| [`srl_tracking_exporter`](apt://ros-kinetic-srl-tracking-exporter): _Various exporters e.g. for SVG renderings_ | Timm Linder | Timm Linder | BSD |
| [`spencer_people_tracking_full`](apt://ros-kinetic-spencer-people-tracking-full): _A metapackage which depends on all subpackages of the SPENCER People Tracking Framework._ | Timm Linder |  | BSD |
| [`pcl_people_detector`](apt://ros-kinetic-pcl-people-detector): _ROS wrapper for the ground-based people detector from the PCL library, based upon the implementation provided by M. Munaro, F. Basso and E. Menegatti. "Tracking people within groups with RGB-D data". In Proceedings of the International Conference on Intelligent Robots and Systems (IROS) 2012, Vilamoura (Portugal), 2012._ | Timm Linder | Matteo Munaro, Timm Linder, Timm Linder | BSD |
| [`spencer_leg_detector_wrapper`](apt://ros-kinetic-spencer-leg-detector-wrapper): _Wrapper that integrates the leg_detector from wg-perception into the SPENCER people tracking framework. The leg_detector needs to be installed separately from https://github.com/wg-perception/people._ | Timm Linder | Timm Linder | BSD |
| [`srl_tracking_logfile_import`](apt://ros-kinetic-srl-tracking-logfile-import): _Imports old CARMEN logfiles containing laser scans and annotations, and allows to publish them as ROS topics_ | Timm Linder | Timm Linder | BSD |
| [`spencer_group_tracking`](apt://ros-kinetic-spencer-group-tracking): _SPENCER components for tracking groups of persons_ | Timm Linder | Timm Linder | BSD |
| [`spencer_tracking_msgs`](apt://ros-kinetic-spencer-tracking-msgs): _Messages used for Person Detection and Tracking_ | Timm Linder, Stefan Breuers, Lucas Beyer | Timm Linder, Stefan Breuers, Lucas Beyer | BSD |
| [`spencer_detected_person_conversion`](apt://ros-kinetic-spencer-detected-person-conversion): _Converter scripts for converting geometry_msgs/PoseArray or people_msgs/PositionMeasurementArray to spencer_tracking_msgs/DetectedPersons, and vice versa._ | Timm Linder |  | BSD |
| [`spencer_people_tracking_launch`](apt://ros-kinetic-spencer-people-tracking-launch): _Launch files for multi-modal people tracking on the SPENCER robot platform_ | Timm Linder | Timm Linder, Stefan Breuers | BSD |
| [`rwth_ground_hog`](apt://ros-kinetic-rwth-ground-hog): _The ground_hog package_ | Christian Dondrup | Christian Dondrup, Dennis Mitzel | GPLv3 |
| [`srl_nearest_neighbor_tracker`](apt://ros-kinetic-srl-nearest-neighbor-tracker): _Nearest-neighbor person tracker_ | Timm Linder | Timm Linder, Fabian Girrbach | BSD |
| [`spencer_social_relations`](apt://ros-kinetic-spencer-social-relations): _Calculates various kinds of spencer_social_relation_msgs/SocialRelations from spencer_tracking_msgs/TrackedPersons_ | Timm Linder |  | BSD |
| [`spencer_social_relation_msgs`](apt://ros-kinetic-spencer-social-relation-msgs): _Messages used for Social Activity Detection and Social Relation Analysis_ | Timm Linder | Timm Linder | BSD |
| [`spencer_tracking_rviz_plugin`](apt://ros-kinetic-spencer-tracking-rviz-plugin): _RViz plugin for visualizing tracked and detected persons and groups_ | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) |
| [`rwth_ground_plane`](apt://ros-kinetic-rwth-ground-plane): _The rwth_ground_plane package_ | Dennis Mitzel, Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD |
| [`spencer_tracking_metrics`](apt://ros-kinetic-spencer-tracking-metrics): _Wrappers for CLEAR MOT and OSPA (multi-object tracking) metrics which use the SPENCER message definitions_ | Timm Linder | Timm Linder, Fabian Girrbach, Other authors (for actual CLEAR MOT and OSPA implementations) | For research use only (PyMot licensing is unclear) |
| [`spencer_bagfile_tools`](apt://ros-kinetic-spencer-bagfile-tools): _spencer_bagfile_tools_ | Timm Linder |  | BSD |
| [`srl_laser_segmentation`](apt://ros-kinetic-srl-laser-segmentation): _Messages and algorithms + ROS nodes for segmentation and annotation of laserscans_ | Timm Linder | Matthias Luber, Timm Linder | BSD |
| [`video_to_bagfile`](apt://ros-kinetic-video-to-bagfile): _Converts video files (e.g. *.mov, *.avi) into ROS bagfiles._ | Timm Linder |  | BSD |
| [`spencer_diagnostics`](apt://ros-kinetic-spencer-diagnostics): _Easy-to-use diagnostic tools (e.g. MonitoredPublisher) that publish diagnostic_msgs/DiagnosticArray messages which can be processed by diagnostic_aggregator and displayed by rqt_runtime_monitor or rqt_robot_monitor._ | Timm Linder | Timm Linder | BSD |
| [`srl_laser_detectors`](apt://ros-kinetic-srl-laser-detectors): _Person detectors for laser range data_ | Timm Linder | Matthias Luber, Kai O. Arras, Timm Linder | BSD |
| [`srl_laser_features`](apt://ros-kinetic-srl-laser-features): _Features that can be calculated on segments of laser range data, based upon the features described in Matthias Luber's PhD thesis_ | Timm Linder | Kai O. Arras, Matthias Luber, Timm Linder | BSD |
| [`track_annotation_tool`](apt://ros-kinetic-track-annotation-tool): _Standalone tool and supplementary RViz plugin for annotating person tracks_ | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) |
| [`spencer_vision_msgs`](apt://ros-kinetic-spencer-vision-msgs): _Messages used for Vision-related tasks in SPENCER_ | Lucas Beyer, Stefan Breuers, Timm Linder | Timm Linder, Stefan Breuers, Lucas Beyer | BSD |
| [`spencer_human_attribute_msgs`](apt://ros-kinetic-spencer-human-attribute-msgs): _Messages used for Human Attribute Recognition_ | Timm Linder | Timm Linder | BSD |
| [`rwth_perception_people_msgs`](apt://ros-kinetic-rwth-perception-people-msgs): _The rwth_perception_people_msgs package_ | Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD |
| [`spencer_detected_person_association`](apt://ros-kinetic-spencer-detected-person-association): _Provides C++ nodelets for fusing spencer_tracking_msgs/DetectedPersons messages output by different detectors, associating detected persons with tracked persons, and associating persons detected by a single detector with fused detections in the form of spencer_tracking_msgs/CompositeDetectedPersons messages._ | Timm Linder |  | BSD |
| [`rwth_upper_body_detector`](apt://ros-kinetic-rwth-upper-body-detector): _The upper_body_detector package_ | Stefan Breuers | Christian Dondrup, Dennis Mitzel | Academic/research use only |
---

# spqrel_navigation
Source Code: https://github.com/LCAS/spqrel_navigation.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spqrel_navigation__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__spqrel_navigation__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: spqrel_navigation
    uri: https://github.com/LCAS/spqrel_navigation.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`spqrel_navigation`](apt://ros-kinetic-spqrel-navigation): _The spqrel_navigation package_ | Marc Hanheide | Luca Iocchi, Giorgio Grisetti, Mayte Lazaro | MIT |
---

# steering_functions
Source Code: https://github.com/iliad-project/steering_functions.git (branch: `iliad`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__steering_functions__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__steering_functions__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: steering_functions
    uri: https://github.com/iliad-project/steering_functions.git
    version: iliad
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`steering_functions`](apt://ros-kinetic-steering-functions): _The steering_functions package_ | Marc Hanheide | Holger Banzhaf | Apache-2.0 |
---

# strands_apps
Source Code: https://github.com/strands-project/strands_apps.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_apps__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_apps__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_apps
    uri: https://github.com/strands-project/strands_apps.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`mongodb_store`](#mongodb_store)
, [`strands_ui`](#strands_ui)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`topic_republisher`](apt://ros-kinetic-topic-republisher): _The topic_republisher package_ | Nick Hawes |  | BSD |
| [`strands_emails`](apt://ros-kinetic-strands-emails): _The strands_emails package_ | Jaime Pulido Fentanes |  | MIT |
| [`ramp_climb`](apt://ros-kinetic-ramp-climb): _Used to navigate through narrow corridors_ | gestom | gestom | MIT |
| [`reconfigure_inflation`](apt://ros-kinetic-reconfigure-inflation): _The reconfigure inflation package_ | Nils Bore | Nils Bore | BSD |
| [`topological_roslaunch`](apt://ros-kinetic-topological-roslaunch): _A package to trigger roslaunch_axserver at topological nodes._ | Nick Hawes | Nick Hawes | MIT |
| [`marathon_reporter`](apt://ros-kinetic-marathon-reporter): _The marathon_reporter package sends mileage and runtime statistics to the STRANDS Robot Marathon server._ | Chris Burbridge |  | GPL |
| [`roslaunch_axserver`](apt://ros-kinetic-roslaunch-axserver): _launch other ROS launch files via an actionlib interface_ | Marc Hanheide | Marc Hanheide | MIT |
| [`watchdog_node`](apt://ros-kinetic-watchdog-node): _The watchdog_node package provides configurable watchdogs that trigger configurable actions._ | Chris Burbridge | Chris Burbridge | BSD |
| [`static_transform_manager`](apt://ros-kinetic-static-transform-manager): _The static_transform_manager package provides a node providing services to set static transformations, similar to starting a tf/static_transform_publisher node._ | Chris Burbridge | Chris Burbridge | BSD |
| [`pose_extractor`](apt://ros-kinetic-pose-extractor): _The pose_extractor package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_apps`](apt://ros-kinetic-strands-apps): _The strands_apps metapackage_ | Christian Dondrup | Christian Dondrup | MIT |
| [`odometry_mileage`](apt://ros-kinetic-odometry-mileage): _The odometry_mileage package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`door_pass`](apt://ros-kinetic-door-pass): _Used to navigate through narrow doors_ | gestom, Bruno Lacerda, Nick Hawes |  | MIT |
| [`state_checker`](apt://ros-kinetic-state-checker): _The state_checker package_ | Rares Ambrus | Rares Ambrus | MIT |
---

# strands_executive
Source Code: https://github.com/strands-project/strands_executive.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_executive
    uri: https://github.com/strands-project/strands_executive.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`strands_navigation`](#strands_navigation)
, [`mongodb_store`](#mongodb_store)
, [`strands_apps`](#strands_apps)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`sim_clock`](apt://ros-kinetic-sim-clock): _A package to run rostime at a configurable rate._ | Nick Hawes | Nick Hawes | MIT |
| [`prism_strands`](apt://ros-kinetic-prism-strands): _The PRISM model checker adapted for use in the STRANDS system. Note you require Java 8 to be set as your default runtime to use this pacakge._ | Bruno Lacerda, Nick Hawes |  | GPL |
| [`strands_executive_msgs`](apt://ros-kinetic-strands-executive-msgs): _Messages used to interact with the STRANDS executive framework._ | Nick Hawes | Nick Hawes | MIT |
| [`gcal_routine`](apt://ros-kinetic-gcal-routine): _The gcal_routine package_ | Marc Hanheide |  | MIT |
| [`task_executor`](apt://ros-kinetic-task-executor): _A package for triggering and monitoring the execution of actionlib-based tasks._ | Nick Hawes | Nick Hawes | MIT |
| [`wait_action`](apt://ros-kinetic-wait-action): _The wait_action package implements an action to wait for a configurable length of time, or until woken._ | nah | Jane Doe | MIT |
| [`scheduler`](apt://ros-kinetic-scheduler): _A task scheduler implemented using mixed integer programming._ | Nick Hawes, Lenka Mudrova | Lenka Mudrova | MIT |
| [`scipoptsuite`](apt://ros-kinetic-scipoptsuite): _This installs version 3.0.2 of SCIP optimisation suite._ | Nick Hawes |  | ZIB Academic License |
| [`mdp_plan_exec`](apt://ros-kinetic-mdp-plan-exec): _The mdp_plan_exec package_ | Bruno Lacerda |  | MIT |
---

# strands_executive_behaviours
Source Code: https://github.com/strands-project/strands_executive_behaviours.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive_behaviours__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_executive_behaviours__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_executive_behaviours
    uri: https://github.com/strands-project/strands_executive_behaviours.git
    version: hydro-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`strands_navigation`](#strands_navigation)
, [`strands_executive`](#strands_executive)
, [`mongodb_store`](#mongodb_store)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `routine_behaviours`: _Code to generate routine robot behaviours, including repsonses to idle and low charge situations._ | Nick Hawes | Nick Hawes | MIT |
| `automated_routine`: _This package provides a way of automatically populating a routine with tasks based on a definition specified using a yaml file._ | Michal Staniaszek |  | MIT |
---

# strands_hri
Source Code: https://github.com/strands-project/strands_hri.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_hri__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_hri__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_hri
    uri: https://github.com/strands-project/strands_hri.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`executive_smach_strands`](#executive_smach_strands)
, [`mongodb_store`](#mongodb_store)
, [`scitos_drivers`](#scitos_drivers)
, [`scitos_apps`](#scitos_apps)
, [`strands_navigation`](#strands_navigation)
, [`strands_ui`](#strands_ui)
, [`strands_apps`](#strands_apps)
, [`strands_perception_people`](#strands_perception_people)
, [`strands_qsr_lib`](#strands_qsr_lib)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`hrsi_velocity_costmaps`](apt://ros-kinetic-hrsi-velocity-costmaps): _The hrsi_velocity_costmap package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`han_action_dispatcher`](apt://ros-kinetic-han-action-dispatcher): _The han_action_dispatcher package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_human_following`](apt://ros-kinetic-strands-human-following): _The strands_human_following package_ | Ferdian Jovan | Ferdian Jovan | MIT |
| [`strands_interaction_behaviours`](apt://ros-kinetic-strands-interaction-behaviours): _The strands_interaction_behaviours package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_hri`](apt://ros-kinetic-strands-hri): _The strands_hri metapackage_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_simple_follow_me`](apt://ros-kinetic-strands-simple-follow-me): _The strands_simple_follow_me package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`hrsi_state_prediction`](apt://ros-kinetic-hrsi-state-prediction): _The hrsi_state_prediction package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_hri_launch`](apt://ros-kinetic-strands-hri-launch): _The strands_hri_launch package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`hrsi_representation`](apt://ros-kinetic-hrsi-representation): _The hrsi_representation package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`hrsi_launch`](apt://ros-kinetic-hrsi-launch): _The hrsi_launch package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_visualise_speech`](apt://ros-kinetic-strands-visualise-speech): _The strands_visualise_speech package_ | Christian Dondrup | Christian Dondrup | LGPL |
| [`strands_human_aware_navigation`](apt://ros-kinetic-strands-human-aware-navigation): _The strands_human_aware_velocity package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_gazing`](apt://ros-kinetic-strands-gazing): _The strands_gazing package_ | Christian Dondrup | Christian Dondrup | MIT |
---

# strands_morse
Source Code: https://github.com/strands-project/strands_morse.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_morse__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_morse__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_morse
    uri: https://github.com/strands-project/strands_morse.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`openni_wrapper`](#openni_wrapper)
, [`strands_movebase`](#strands_movebase)
, [`scitos_apps`](#scitos_apps)
, [`strands_apps`](#strands_apps)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`strands_morse`](apt://ros-kinetic-strands-morse): _The strands_morse package_ | Marc Hanheide, Lars Kunze, Chris Burbridge | Lars Kunze, Chris Burbridge | BSD |
---

# strands_movebase
Source Code: https://github.com/strands-project/strands_movebase.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_movebase__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_movebase__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_movebase
    uri: https://github.com/strands-project/strands_movebase.git
    version: indigo-devel
```

__depends on the following repositories:__

[`mongodb_store`](#mongodb_store)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`param_loader`](apt://ros-kinetic-param-loader): _The param_loader package_ | Bruno Lacerda |  | MIT |
| [`calibrate_chest`](apt://ros-kinetic-calibrate-chest): _This package contains one node that calculates the angle and height between the camera publishing on topic /chest_xtion and the floor. This data is saved in the mongodb_store and published by another node when starting the robot with the scitos_bringup launch file._ | Nils Bore | Nils Bore | BSD |
| [`movebase_state_service`](apt://ros-kinetic-movebase-state-service): _This service returns the local and global costmaps as image with the global and local plans overlaid. It also returns the last image from the camera._ | nbore | Nils Bore, Bruno Lacerda | BSD |
| [`strands_description`](apt://ros-kinetic-strands-description): _The strands_description package contains the description of the optional chest camera of the STRANDS robot._ | Nils Bore | Nils Bore | MIT |
| [`strands_navfn`](apt://ros-kinetic-strands-navfn): _This package is a copy of the navfn package, with a small edit to allow for setting of the goal_tolerance param at runtime. The navfn package is currently maintained by David V. Lu!! davidvlu@gmail.com and Michael Ferguson mferguson@fetchrobotics.com navfn provides a fast interpolated navigation function that can be used to create plans for a mobile base. The planner assumes a circular robot and operates on a costmap to find a minimum cost plan from a start point to an end point in a grid. The navigation function is computed with Dijkstra's algorithm, but support for an A* heuristic may also be added in the near future. navfn also provides a ROS wrapper for the navfn planner that adheres to the nav_core::BaseGlobalPlanner interface specified in_ | Bruno Lacerda | Kurt Konolige, Eitan Marder-Eppstein, contradict@gmail.com | BSD |
| [`strands_movebase`](apt://ros-kinetic-strands-movebase): _This package contains components for using the ROS move base together with the Scitos G5 robot. There is options for running obstacle avoidance both with only laser and with an additional depth-sensing camera mounted in front. The additional nodes in the package are for processing the incoming clouds from the camera for obstacle avoidance._ | nbore | Nils Bore, Bruno Lacerda | MIT |
---

# strands_navigation
Source Code: https://github.com/strands-project/strands_navigation.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_navigation__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_navigation__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_navigation
    uri: https://github.com/strands-project/strands_navigation.git
    version: indigo-devel
```

__depends on the following repositories:__

[`fremen`](#fremen)
, [`executive_smach_strands`](#executive_smach_strands)
, [`mongodb_store`](#mongodb_store)
, [`scitos_apps`](#scitos_apps)
, [`strands_apps`](#strands_apps)
, [`strands_morse`](#strands_morse)
, [`strands_movebase`](#strands_movebase)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`topological_rviz_tools`](apt://ros-kinetic-topological-rviz-tools): _Topological map construction for strands_ | Michal Staniaszek | Michal Staniaszek | BSD |
| [`monitored_navigation`](apt://ros-kinetic-monitored-navigation): _The monitored_navigation package_ | Bruno Lacerda |  | MIT |
| [`pose_initialiser`](apt://ros-kinetic-pose-initialiser): _The pose_initialiser package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| [`strands_navigation`](apt://ros-kinetic-strands-navigation): _The strands_navigation package_ | Bruno Lacerda |  | MIT |
| [`strands_navigation_msgs`](apt://ros-kinetic-strands-navigation-msgs): _The strands_navigation_msgs package_ | Bruno Lacerda | Bruno Lacerda | MIT |
| [`topological_navigation`](apt://ros-kinetic-topological-navigation): _The topological_navigation package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| [`emergency_behaviours`](apt://ros-kinetic-emergency-behaviours): _The emergency_behaviours package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| [`nav_goals_generator`](apt://ros-kinetic-nav-goals-generator): _The nav_goals_generator package_ | Lars Kunze | Lars Kunze | MIT |
| [`topological_utils`](apt://ros-kinetic-topological-utils): _The topological_utils package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes, gpdas | MIT |
| [`topological_logging_manager`](apt://ros-kinetic-topological-logging-manager): _The topological_logging_manager package_ | cdondrup |  | MIT |
| [`joy_map_saver`](apt://ros-kinetic-joy-map-saver): _The map_saver package_ | Jaime Pulido Fentanes, Christian Dondrup | Christian Dondrup, Jaime Pulido Fentanes | MIT |
---

# strands_perception_people
Source Code: https://github.com/strands-project/strands_perception_people.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_perception_people__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_perception_people__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_perception_people
    uri: https://github.com/strands-project/strands_perception_people.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`strands_navigation`](#strands_navigation)
, [`mongodb_store`](#mongodb_store)
, [`bayes_tracking`](#bayes_tracking)
, [`people_detection`](#people_detection)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`vision_people_logging`](apt://ros-kinetic-vision-people-logging): _The vision_people_logging package_ | Lucas Beyer | Lucas Beyer | MIT |
| [`odometry_to_motion_matrix`](apt://ros-kinetic-odometry-to-motion-matrix): _The odometry_to_motion_matrix package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`human_trajectory`](apt://ros-kinetic-human-trajectory): _A package that stitch human poses together to create a trajectory for the human_ | Ferdian Jovan | Ferdian Jovan | MIT |
| [`people_tracker_emulator`](apt://ros-kinetic-people-tracker-emulator): _The people_tracker_emulator package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`visual_odometry`](apt://ros-kinetic-visual-odometry): _The visual_odometry package_ | Marc Hanheide | Christian Dondrup, Dennis Mitzel | GPL-3 |
| [`bayes_people_tracker_logging`](apt://ros-kinetic-bayes-people-tracker-logging): _The bayes_people_tracker_logging package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`bayes_people_tracker`](apt://ros-kinetic-bayes-people-tracker): _The bayes_people_tracker package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`perception_people_launch`](apt://ros-kinetic-perception-people-launch): _The perception_people_launch package_ | Marc Hanheide | Christian Dondrup, Dennis Mitzel | MIT |
| [`rwth_upper_body_skeleton_random_walk`](apt://ros-kinetic-rwth-upper-body-skeleton-random-walk): _The upper_body_skeleton package_ | Umer Rafi |  | MIT |
| [`detector_msg_to_pose_array`](apt://ros-kinetic-detector-msg-to-pose-array): _The detector_msg_to_pose_array package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`ground_plane_estimation`](apt://ros-kinetic-ground-plane-estimation): _The ground_plane_estimation package_ | Marc Hanheide | Dennis Mitzel, Christian Dondrup | BSD |
| [`people_tracker_filter`](apt://ros-kinetic-people-tracker-filter): _The people_tracker_filter package_ | Marc Hanheide | Christian Dondrup | MIT |
| [`mdl_people_tracker`](apt://ros-kinetic-mdl-people-tracker): _The mdl_people_tracker package_ | Marc Hanheide | Dennis Mitzel, Christian Dondrup | BSD |
| [`strands_perception_people`](apt://ros-kinetic-strands-perception-people): _The strands_perception_people metapackage_ | Marc Hanheide | Christian Dondrup | MIT |
| [`upper_body_detector`](apt://ros-kinetic-upper-body-detector): _The upper_body_detector package_ | Marc Hanheide | Christian Dondrup, Dennis Mitzel | BSD |
---

# strands_qsr_lib
Source Code: https://github.com/strands-project/strands_qsr_lib.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_qsr_lib__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_qsr_lib__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_qsr_lib
    uri: https://github.com/strands-project/strands_qsr_lib.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`qsr_lib`](apt://ros-kinetic-qsr-lib): _The qsr_lib package_ | Yiannis Gatsoulis, Marc Hanheide |  | MIT |
| [`qsr_prob_rep`](apt://ros-kinetic-qsr-prob-rep): _The qsr_prob_rep package_ | Marc Hanheide | Christian Dondrup | GPLv2 |
| [`strands_qsr_lib`](apt://ros-kinetic-strands-qsr-lib): _The strands_qsr_lib metapackage_ | Yiannis Gatsoulis, Marc Hanheide |  | MIT |
---

# strands_recovery_behaviours
Source Code: https://github.com/strands-project/strands_recovery_behaviours.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_recovery_behaviours__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_recovery_behaviours__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_recovery_behaviours
    uri: https://github.com/strands-project/strands_recovery_behaviours.git
    version: hydro-devel
```

__depends on the following repositories:__

[`executive_smach_strands`](#executive_smach_strands)
, [`strands_social`](#strands_social)
, [`scitos_common`](#scitos_common)
, [`scitos_apps`](#scitos_apps)
, [`strands_navigation`](#strands_navigation)
, [`strands_ui`](#strands_ui)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`strands_recovery_behaviours`](apt://ros-kinetic-strands-recovery-behaviours): _The strands_recovery_behaviours_ | Bruno Lacerda | Bruno Lacerda | MIT |
| [`backtrack_behaviour`](apt://ros-kinetic-backtrack-behaviour): _The backtrack_behaviour package_ | Nils Bore |  | MIT |
| [`strands_monitored_nav_states`](apt://ros-kinetic-strands-monitored-nav-states): _The strands_monitored_nav_states package_ | Bruno Lacerda |  | MIT |
| [`strands_human_help`](apt://ros-kinetic-strands-human-help): _The strands_human_help package_ | Bruno Lacerda |  | MIT |
| [`backoff_behaviour`](apt://ros-kinetic-backoff-behaviour): _Recovery behaviour that allows to aleviate mover_base mistakes._ | gestom | Tom Krajnik | MIT |
| [`walking_group_recovery`](apt://ros-kinetic-walking-group-recovery): _The AAF walking group monitored navigation recovery package_ | Nils Bore | Nils Bore | BSD |
---

# strands_social
Source Code: https://github.com/strands-project/strands_social.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_social__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_social__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_social
    uri: https://github.com/strands-project/strands_social.git
    version: hydro-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`image_branding`](apt://ros-kinetic-image-branding): _The image_branding package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| [`social_card_reader`](apt://ros-kinetic-social-card-reader): _Can read a limited amount of commands from cards presented to its camera_ | Tom Krajnik | Tom Krajnik | MIT |
| [`strands_social`](apt://ros-kinetic-strands-social): _The strands_social metapackage_ | Christian Dondrup | Christian Dondrup | MIT |
| [`strands_tweets`](apt://ros-kinetic-strands-tweets): _The strands_tweets package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
| [`fake_camera_effects`](apt://ros-kinetic-fake-camera-effects): _The fake_camera_effects package_ | Christian Dondrup | Christian Dondrup | MIT |
| [`card_image_tweet`](apt://ros-kinetic-card-image-tweet): _The card_image_tweet package_ | Jaime Pulido Fentanes | Jaime Pulido Fentanes | MIT |
---

# strands_ui
Source Code: https://github.com/strands-project/strands_ui.git (branch: `hydro-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_ui__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_ui__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_ui
    uri: https://github.com/strands-project/strands_ui.git
    version: hydro-devel
```

__depends on the following repositories:__

[`rosbridge_suite_lcas`](#rosbridge_suite_lcas)
, [`twitter_bootstrap`](#twitter_bootstrap)
, [`mongodb_store`](#mongodb_store)
, [`strands_webtools`](#strands_webtools)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`pygame_managed_player`](apt://ros-kinetic-pygame-managed-player): _This implements a pygame based player class that can (and should) be instantiated in any sound playing nodes (e.g. Mary, Music player of the walking group, sample playing for navigation feedback, etc.) It uses some negotiation between different instances of this class using a shared ROS topic and priorities to control the volume. E.g. speech output should be set to a high priority (1.0), ensuring that it always take preference over e.g. music (by assigning a music playing node a priority of 0.8). The volume is controlled by min_vol and max_vol, being floats between 0.0 (muted) and 1.0 (max volume). The player sets the volume to min_vol when another player with higher priority starts playing and sets it back to max_vol when that other component stops. Furthermore, the class wraps the strange pygame event handling into an event-driven framework, where programmers can register a stop_callback to be called whenever the playing ends. Also, optionally, play methods can be used blocking to wait for a tune to finish playing._ | Marc Hanheide | Marc Hanheide | MIT |
| [`mary_tts`](apt://ros-kinetic-mary-tts): _The mary-tts package_ | Marc Hanheide |  | MARY License |
| [`music_player`](apt://ros-kinetic-music-player): _The media player for AAF, working with general mp3 folders_ | Nils Bore | Nils Bore | BSD |
| [`sound_player_server`](apt://ros-kinetic-sound-player-server): _The media player for AAF, working with general mp3 folders_ | Nils Bore | Nils Bore | BSD |
| [`strands_webserver`](apt://ros-kinetic-strands-webserver): _A webserver which responds to ROS service calls to display content._ | Nick Hawes, Chris Burbridge | Nick Hawes, Chris Burbridge | MIT |
| [`mongodb_media_server`](apt://ros-kinetic-mongodb-media-server): _The mongodb_media_server package provides a web based interface for storing and retrieving media files in a mongodb database._ | Chris Burbridge |  | MIT |
| [`strands_ui`](apt://ros-kinetic-strands-ui): _The strands_ui metapackage_ | Christian Dondrup | Christian Dondrup | MIT |
| [`robot_talk`](apt://ros-kinetic-robot-talk): _The robot_talk package_ | Lars Kunze |  | BSD |
---

# strands_webtools
Source Code: https://github.com/strands-project/strands_webtools.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_webtools__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__strands_webtools__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_webtools
    uri: https://github.com/strands-project/strands_webtools.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`rosbridge_suite_lcas`](#rosbridge_suite_lcas)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`strands_webtools`](apt://ros-kinetic-strands-webtools): _Remote control our robots via a browser_ | Lars Kunze | Lars Kunze, Nick Hawes, Marc Hanheide | BSD |
---

# tf_bag
Source Code: https://github.com/LCAS/tf_bag.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tf_bag__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tf_bag__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: tf_bag
    uri: https://github.com/LCAS/tf_bag.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`tf_bag`](apt://ros-kinetic-tf-bag): _Utilities to transparently use tf data recorded with rosbag_ | Manuel Fernandez-Carmona | Marco Esposito | LGPLv3 |
---

# thin_navigation
Source Code: https://bitbucket.org/mhanheide/thin_navigation.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thin_navigation__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thin_navigation__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: thin_navigation
    uri: https://bitbucket.org/mhanheide/thin_navigation.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`thin_navigation`](apt://ros-kinetic-thin-navigation): _The thin_navigation package_ | Marc Hanheide | Giorgio Grisetti | TODO |
---

# thorvald
Source Code: https://github.com/LCAS/Thorvald.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thorvald__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__thorvald__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: thorvald
    uri: https://github.com/LCAS/Thorvald.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`velodyne_simulator8`](#velodyne_simulator8)
, [`depth_sensors`](#depth_sensors)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`thorvald_msgs`](apt://ros-kinetic-thorvald-msgs): _The thorvald_msgs package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_base`](apt://ros-kinetic-thorvald-base): _This package handles communication between ros and the robot's CANopen network. CAN communication is by means of a PCAN-USB adapter and the excellent cob_generic_can package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_teleop`](apt://ros-kinetic-thorvald-teleop): _This package converts joy messages into velocity commands for the Thorvald robotic platform_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_gui`](apt://ros-kinetic-thorvald-gui): _GUIs for the Thorvald II robot_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_description`](apt://ros-kinetic-thorvald-description): _A package for generating Thorvald II model descriptions_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald`](apt://ros-kinetic-thorvald): _Metapackage for Thorvald II software_ | Lars Grimstad |  | TODO |
| [`thorvald_twist_mux`](apt://ros-kinetic-thorvald-twist-mux): _The thorvald_twist_mux package_ | Lars Grimstad |  | TODO |
| [`thorvald_can_devices`](apt://ros-kinetic-thorvald-can-devices): _This package provide an interface for motor drives (and soon also one for batteries) connected to a CAN network._ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_example_robots`](apt://ros-kinetic-thorvald-example-robots): _Launch files for bringing up Thorvald II robots_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_bringup`](apt://ros-kinetic-thorvald-bringup): _Launch files for bringing up Thorvald II robots_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_gazebo_plugins`](apt://ros-kinetic-thorvald-gazebo-plugins): _The thorvald_gazebo_plugins package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_simulator`](apt://ros-kinetic-thorvald-simulator): _Metapackage for Thorvald II simulation software_ | Lars Grimstad |  | TODO |
| [`thorvald_2dnav`](apt://ros-kinetic-thorvald-2dnav): _The thorvald_2dnav package_ | Lars Grimstad | Lars Grimstad | Proprietary |
---

# tradr_uol
Source Code: https://github.com/LCAS/tradr_uol.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tradr_uol__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__tradr_uol__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: tradr_uol
    uri: https://github.com/LCAS/tradr_uol.git
    version: master
```

__depends on the following repositories:__

[`pcl_conversions_c11`](#pcl_conversions_c11)
, [`pcl_catkin_c11`](#pcl_catkin_c11)
, [`perception_pcl_c11`](#perception_pcl_c11)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`nifti_teleop`](apt://ros-kinetic-nifti-teleop): _The nifti_teleop package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Francis Colas, Renaud Dubé, Abel Gawel, Martin Pecka | BSD |
| [`nifti_robot_driver_msgs`](apt://ros-kinetic-nifti-robot-driver-msgs): _The nifti_robot_driver_msgs package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Francis Colas | BSD |
| [`vrep_ugv_simulation`](apt://ros-kinetic-vrep-ugv-simulation): _The VREP UGV simulation package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Luigi Freda and Mario Gianni | BSD |
| [`vrep_common`](apt://ros-kinetic-vrep-common): _Common messages_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Marc | GPLv3 |
| [`robot_trajectory_saver_msgs`](apt://ros-kinetic-robot-trajectory-saver-msgs): _The robot_trajectory_saver_msgs package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`patrolling_build_graph_msgs`](apt://ros-kinetic-patrolling-build-graph-msgs): _The patrolling_build_graph_msgs package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`tradr_trajectory_control`](apt://ros-kinetic-tradr-trajectory-control): _The trajectory control package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`tradr_path_planner_rviz_wp_plugin`](apt://ros-kinetic-tradr-path-planner-rviz-wp-plugin): _The tradr_path_planner_rviz_wp_plugin package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`exploration_msgs`](apt://ros-kinetic-exploration-msgs): _The exploration_msgs package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`networkanalysis_msgs`](apt://ros-kinetic-networkanalysis-msgs): _Network analysis package in ROS, messages. Developed for TRADR-TJEX_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`nifti_robot_description`](apt://ros-kinetic-nifti-robot-description): _The package containing the NIFTI robot 3D model data which can be loaded in Rviz._ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`ms_octomap_mapping`](apt://ros-kinetic-ms-octomap-mapping): _Mapping tools to be used with the_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Armin Hornung | BSD |
| [`tradr_path_planner`](apt://ros-kinetic-tradr-path-planner): _The tradr_path_planner package - path planner_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`ms_octomap_server`](apt://ros-kinetic-ms-octomap-server): _octomap_server loads a 3D map (as Octree-based OctoMap) and distributes it to other nodes in a compact binary format. It also allows to incrementally build 3D OctoMaps, and provides map saving in the node octomap_saver._ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Armin Hornung | BSD |
| [`stamped_msgs`](apt://ros-kinetic-stamped-msgs): _std_msgs with headers (timestamps)._ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | TRADR |
| [`tradr_trajectory_control_msgs`](apt://ros-kinetic-tradr-trajectory-control-msgs): _The tradr_trajectory_control_msgs package_ | Riccardo Polvara, Marc Hanheide, Mario Gianni |  | BSD |
| [`wireless_network_msgs`](apt://ros-kinetic-wireless-network-msgs): _A set of useful messages for the TRADR project related to Wireless network monitoring, mapping and predictions_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Ramviyas Parasuraman, Sergio Caccamo | BSD |
| [`vrep_ugv_plugin`](apt://ros-kinetic-vrep-ugv-plugin): _V-REP plugin for ROS interface - modified by Alcor for enabling track_vel_cmd messages for the ugv_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Marc | GPLv3 |
| [`nifti_launchers`](apt://ros-kinetic-nifti-launchers): _Global launchers and configuration files_ | Riccardo Polvara, Marc Hanheide, Mario Gianni | Francis Colas | BSD |
---

# turtlebot_apps
Source Code: https://github.com/LCAS/turtlebot_apps.git (branch: `indigo`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_apps__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_apps__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: turtlebot_apps
    uri: https://github.com/LCAS/turtlebot_apps.git
    version: indigo
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`turtlebot_apps`](apt://ros-kinetic-turtlebot-apps): _turtlebot_apps is a group of simple demos and exmaples to run on your TurtleBot to help you get started with ROS and TurtleBot._ | Marc Hanheide |  | BSD |
| [`turtlebot_follower`](apt://ros-kinetic-turtlebot-follower): _Follower for the turtlebot. Follows humans and robots around by following the centroid of a box points in front of the turtlebot._ | Marc Hanheide | Tony Pratkanis | BSD |
| [`turtlebot_rapps`](apt://ros-kinetic-turtlebot-rapps): _The core set of turtlebot 'app manager' apps are defined in this package._ | Marc Hanheide |  | BSD |
| [`turtlebot_calibration`](apt://ros-kinetic-turtlebot-calibration): _turtlebot_calibration_ | Marc Hanheide | Wim Meeussen | BSD |
| [`turtlebot_navigation`](apt://ros-kinetic-turtlebot-navigation): _turtlebot_navigation_ | Marc Hanheide | Tully Foote | BSD |
| [`turtlebot_actions`](apt://ros-kinetic-turtlebot-actions): _turtlebot_actions provides several basic actionlib actions for the TurtleBot._ | Marc Hanheide | Helen Oleynikova, Melonee Wise | BSD |
---

# turtlebot_simulator
Source Code: https://github.com/LCAS/turtlebot_simulator.git (branch: `indigo`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_simulator__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__turtlebot_simulator__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: turtlebot_simulator
    uri: https://github.com/LCAS/turtlebot_simulator.git
    version: indigo
```

__depends on the following repositories:__

[`turtlebot_apps`](#turtlebot_apps)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`turtlebot_simulator`](apt://ros-kinetic-turtlebot-simulator): _Catkin metapackage for the turtlebot_simulator stack_ | Marc Hanheide | Willow | BSD |
| [`turtlebot_stdr`](apt://ros-kinetic-turtlebot-stdr): _Stdr version of turtlebot simulation. Convenient to test 2D-navigation related stuffs_ | Marc Hanheide | Mehdi Tlili | BSD |
| [`turtlebot_gazebo`](apt://ros-kinetic-turtlebot-gazebo): _Gazebo launchers and worlds for TurtleBot simulation_ | Marc Hanheide | Willow Garage | BSD |
| [`turtlebot_stage`](apt://ros-kinetic-turtlebot-stage): _Stage version of turtlebot simulation. Convenient to test 2D-navigation related stuffs_ | Marc Hanheide | Jorge Santos | BSD |
---

# twitter_bootstrap
Source Code: https://github.com/strands-project/twitter_bootstrap.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__twitter_bootstrap__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__twitter_bootstrap__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: twitter_bootstrap
    uri: https://github.com/strands-project/twitter_bootstrap.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`twitter_bootstrap`](apt://ros-kinetic-twitter-bootstrap): _This package contains the source for Bootstrap and exposes it to catkin in a way that makes it useable within ROS nodes which create webpages. All code under bootstrap is licensed and authored according to the original documentation of that package._ | Nick Hawes |  | MIT |
---

# um7
Source Code: https://github.com/LCAS/um7.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__um7__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__um7__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: um7
    uri: https://github.com/LCAS/um7.git
    version: indigo-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`um7`](apt://ros-kinetic-um7): _The um7 package provides a C++ implementation of the CH Robotics serial protocol, and a corresponding ROS node for publishing standard ROS orientation topics from a UM7._ | Michael Hutchinson, Michael Hutchinson | Mike Purvis, Alex Brown | BSD |
---

# uol_cmp9767m
Source Code: https://github.com/LCAS/CMP9767M.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__uol_cmp9767m__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__uol_cmp9767m__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: uol_cmp9767m
    uri: https://github.com/LCAS/CMP9767M.git
    version: master
```

__depends on the following repositories:__

[`velodyne_simulator8`](#velodyne_simulator8)
, [`strands_navigation`](#strands_navigation)
, [`thorvald`](#thorvald)
, [`depth_sensors`](#depth_sensors)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`uol_cmp9767m_tutorial`](apt://ros-kinetic-uol-cmp9767m-tutorial): _The uol_cmp9767m_tutorial package_ | mhanheide | mhanheide, gcielniak, gpdas | TODO |
| [`uol_cmp9767m_base`](apt://ros-kinetic-uol-cmp9767m-base): _The uol_cmp9767m_base package_ | mhanheide | mhanheide, gpdas | TODO |
---

# v4r
Source Code: https://github.com/strands-project/v4r.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__v4r__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__v4r__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: v4r
    uri: https://github.com/strands-project/v4r.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `v4r`: _The Vision for Robotics Library of ACIN TUW_ | Thomas Faeulhammer, Sergey Alexandrov, Michael Zillich |  | MIT |
---

# velodyne_oru
Source Code: https://github.com/dan11003/velodyne_pointcloud_oru (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_oru__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_oru__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: velodyne_oru
    uri: https://github.com/dan11003/velodyne_pointcloud_oru
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`velodyne_pointcloud_oru`](apt://ros-kinetic-velodyne-pointcloud-oru): _Copy of velodyne_pointcloud - Point cloud conversions for Velodyne 3D LIDARs._ | Daniel Adolfsson |  | BSD |
---

# velodyne_simulator8
Source Code: https://github.com/LCAS/velodyne_simulator.git (branch: `gazebo8`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_simulator8__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__velodyne_simulator8__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: velodyne_simulator8
    uri: https://github.com/LCAS/velodyne_simulator.git
    version: gazebo8
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`velodyne_simulator8`](apt://ros-kinetic-velodyne-simulator8): _Metapackage allowing easy installation of Velodyne simulation components._ | Manuel Fernandez-Carmona | Kevin Hallenbeck | BSD |
| [`velodyne_description8`](apt://ros-kinetic-velodyne-description8): _URDF and meshes describing Velodyne laser scanners._ | Manuel Fernandez-Carmona | Kevin Hallenbeck | BSD |
| [`velodyne_gazebo_plugins8`](apt://ros-kinetic-velodyne-gazebo-plugins8): _Gazebo plugin to provide simulated data from Velodyne laser scanners._ | Manuel Fernandez-Carmona | Kevin Hallenbeck | BSD |
---

# whycon
Source Code: https://github.com/LCAS/whycon.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__whycon__ubuntu_xenial_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Kdev__whycon__ubuntu_xenial_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: whycon
    uri: https://github.com/LCAS/whycon.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |

