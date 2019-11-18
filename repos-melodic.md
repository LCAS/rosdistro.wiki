{'acado': {'external_dependencies': set(['catkin']),
           'internal_dependencies': set([]),
           'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__acado__ubuntu_bionic_amd64/',
           'packages': {'acado': {'authors': '',
                                  'deps': set(['catkin']),
                                  'description': 'ACADO Toolkit',
                                  'license': 'LGPLv3',
                                  'maintainers': ['Marc Hanheide'],
                                  'name': 'acado',
                                  'repository': 'acado',
                                  'status': 'released'}},
           'required_by_repositories': set([]),
           'requires_repositories': set([]),
           'status': 'released',
           'type': 'git',
           'url': 'https://github.com/LCAS/acado.git',
           'version': 'stable'},
 'bayes_tracking': {'external_dependencies': set(['catkin',
                                                  'cv_bridge',
                                                  'roscpp']),
                    'internal_dependencies': set([]),
                    'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__bayes_tracking__ubuntu_bionic_amd64/',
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
                    'required_by_repositories': set([]),
                    'requires_repositories': set([]),
                    'status': 'released',
                    'type': 'git',
                    'url': 'https://github.com/LCAS/bayestracking.git',
                    'version': 'master'},
 'catkin_simple': {'external_dependencies': set(['catkin']),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__catkin_simple__ubuntu_bionic_amd64/',
                   'packages': {'catkin_simple': {'authors': ['William Woodall',
                                                              'Dirk Thomas'],
                                                  'deps': set(['catkin']),
                                                  'description': 'catkin, simpler',
                                                  'license': 'BSD',
                                                  'maintainers': ['Marc Hanheide'],
                                                  'name': 'catkin_simple',
                                                  'repository': 'catkin_simple',
                                                  'status': 'released'}},
                   'required_by_repositories': set([]),
                   'requires_repositories': set([]),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/LCAS/catkin_simple.git',
                   'version': 'master'},
 'franka_ros_lcas': {'external_dependencies': set(['actionlib',
                                                   'actionlib_msgs',
                                                   'control_msgs',
                                                   'controller_interface',
                                                   'controller_manager',
                                                   'dynamic_reconfigure',
                                                   'eigen',
                                                   'geometry_msgs',
                                                   'hardware_interface',
                                                   'joint_limits_interface',
                                                   'joint_state_publisher',
                                                   'libfranka',
                                                   'message_generation',
                                                   'message_runtime',
                                                   'panda_moveit_config',
                                                   'pluginlib',
                                                   'realtime_tools',
                                                   'robot_state_publisher',
                                                   'roscpp',
                                                   'rospy',
                                                   'sensor_msgs',
                                                   'std_msgs',
                                                   'tf',
                                                   'tf2_msgs',
                                                   'urdf',
                                                   'xacro',
                                                   'xmlrpcpp']),
                     'internal_dependencies': set([]),
                     'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__franka_ros_lcas__ubuntu_bionic_amd64/',
                     'packages': {'franka_control': {'authors': ['Franka Emika GmbH'],
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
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
                                                     'description': u'franka_control provides a hardware node to control a Franka Emika research robot',
                                                     'license': 'Apache 2.0',
                                                     'maintainers': ['Riccardo Polvara',
                                                                     'Mohamed Sorour',
                                                                     'Marc Hanheide'],
                                                     'name': 'franka_control',
                                                     'repository': 'franka_ros_lcas',
                                                     'status': 'source'},
                                  'franka_description': {'authors': ['Franka Emika GmbH'],
                                                         'deps': set(['xacro']),
                                                         'description': u'franka_description contains URDF files and meshes of Franka Emika robots',
                                                         'license': 'Apache 2.0',
                                                         'maintainers': ['Riccardo Polvara',
                                                                         'Mohamed Sorour',
                                                                         'Marc Hanheide'],
                                                         'name': 'franka_description',
                                                         'repository': 'franka_ros_lcas',
                                                         'status': 'source'},
                                  'franka_example_controllers': {'authors': ['Franka Emika GmbH'],
                                                                 'deps': set(['controller_interface',
                                                                              'dynamic_reconfigure',
                                                                              'eigen',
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
                                                                 'description': u'franka_example_controllers provides example code for controlling Franka Emika research robots with ros_control',
                                                                 'license': 'Apache 2.0',
                                                                 'maintainers': ['Riccardo Polvara',
                                                                                 'Mohamed Sorour',
                                                                                 'Marc Hanheide'],
                                                                 'name': 'franka_example_controllers',
                                                                 'repository': 'franka_ros_lcas',
                                                                 'status': 'source'},
                                  'franka_gripper': {'authors': ['Franka Emika GmbH'],
                                                     'deps': set(['actionlib',
                                                                  'actionlib_msgs',
                                                                  'control_msgs',
                                                                  'libfranka',
                                                                  'message_generation',
                                                                  'message_runtime',
                                                                  'roscpp',
                                                                  'sensor_msgs',
                                                                  'xmlrpcpp']),
                                                     'description': u'This package implements the franka gripper of type Franka Hand for the use in ros',
                                                     'license': 'Apache 2.0',
                                                     'maintainers': ['Riccardo Polvara',
                                                                     'Mohamed Sorour',
                                                                     'Marc Hanheide'],
                                                     'name': 'franka_gripper',
                                                     'repository': 'franka_ros_lcas',
                                                     'status': 'source'},
                                  'franka_hw': {'authors': ['Franka Emika GmbH'],
                                                'deps': set(['controller_interface',
                                                             'hardware_interface',
                                                             'joint_limits_interface',
                                                             'libfranka',
                                                             'roscpp',
                                                             'urdf']),
                                                'description': u'franka_hw provides hardware interfaces for using Franka Emika research robots with ros_control',
                                                'license': 'Apache 2.0',
                                                'maintainers': ['Riccardo Polvara',
                                                                'Mohamed Sorour',
                                                                'Marc Hanheide'],
                                                'name': 'franka_hw',
                                                'repository': 'franka_ros_lcas',
                                                'status': 'source'},
                                  'franka_msgs': {'authors': ['Franka Emika GmbH'],
                                                  'deps': set(['message_generation',
                                                               'message_runtime',
                                                               'std_msgs']),
                                                  'description': u'franka_msgs provides messages specific to Franka Emika research robots',
                                                  'license': 'Apache 2.0',
                                                  'maintainers': ['Riccardo Polvara',
                                                                  'Mohamed Sorour',
                                                                  'Marc Hanheide'],
                                                  'name': 'franka_msgs',
                                                  'repository': 'franka_ros_lcas',
                                                  'status': 'source'},
                                  'franka_ros': {'authors': ['Franka Emika GmbH'],
                                                 'deps': set(['franka_control',
                                                              'franka_description',
                                                              'franka_example_controllers',
                                                              'franka_gripper',
                                                              'franka_hw',
                                                              'franka_msgs',
                                                              'franka_visualization',
                                                              'panda_moveit_config']),
                                                 'description': u'franka_ros is a metapackage for all Franka Emika ROS packages',
                                                 'license': 'Apache 2.0',
                                                 'maintainers': ['Riccardo Polvara',
                                                                 'Mohamed Sorour',
                                                                 'Marc Hanheide'],
                                                 'name': 'franka_ros',
                                                 'repository': 'franka_ros_lcas',
                                                 'status': 'source'},
                                  'franka_visualization': {'authors': ['Franka Emika GmbH'],
                                                           'deps': set(['franka_description',
                                                                        'libfranka',
                                                                        'roscpp',
                                                                        'sensor_msgs',
                                                                        'xacro']),
                                                           'description': u'This package contains visualization tools for Franka Emika.',
                                                           'license': 'Apache 2.0',
                                                           'maintainers': ['Riccardo Polvara',
                                                                           'Mohamed Sorour',
                                                                           'Marc Hanheide'],
                                                           'name': 'franka_visualization',
                                                           'repository': 'franka_ros_lcas',
                                                           'status': 'source'}},
                     'required_by_repositories': set([]),
                     'requires_repositories': set([]),
                     'status': 'source',
                     'type': 'git',
                     'url': 'https://github.com/LCAS/franka_ros.git',
                     'version': 'kinetic-devel'},
 'fremen': {'external_dependencies': set(['actionlib',
                                          'actionlib_msgs',
                                          'genmsg',
                                          'image_transport',
                                          'libfftw3',
                                          'libpcl-all',
                                          'libpcl-all-dev',
                                          'message_generation',
                                          'message_runtime',
                                          'mongodb',
                                          'mongodb-dev',
                                          'mongodb_store',
                                          'move_base_msgs',
                                          'nav_msgs',
                                          'octomap',
                                          'octomap_server',
                                          'pcl_conversions',
                                          'pcl_ros',
                                          'python-webpy',
                                          'roscpp',
                                          'rospy',
                                          'sensor_msgs',
                                          'std_msgs',
                                          'tf',
                                          'visualization_msgs']),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__fremen__ubuntu_bionic_amd64/',
            'packages': {'fremen2dgrid': {'authors': ['Tom Krajnik'],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'genmsg',
                                                       'message_runtime',
                                                       'nav_msgs',
                                                       'roscpp']),
                                          'description': u"Fremen2dgrid is a tool for prediction of cells' occupancy of 2d grids based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.",
                                          'license': 'MIT',
                                          'maintainers': ['Tom Krajnik'],
                                          'name': 'fremen2dgrid',
                                          'repository': 'fremen',
                                          'status': 'source'},
                         'fremenarray': {'authors': ['Tom Krajnik'],
                                         'deps': set(['actionlib',
                                                      'actionlib_msgs',
                                                      'genmsg',
                                                      'message_runtime',
                                                      'roscpp']),
                                         'description': u'FremenArray is a tool for prediction of large arrays of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.',
                                         'license': 'MIT',
                                         'maintainers': ['Tom Krajnik'],
                                         'name': 'fremenarray',
                                         'repository': 'fremen',
                                         'status': 'source'},
                         'fremengrid': {'authors': ['Tom Krajnik'],
                                        'deps': set(['actionlib',
                                                     'actionlib_msgs',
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
                                        'description': u'Frequency Map Enhanced 3D occupancy grid - non uniform Fourier transform version',
                                        'license': 'MIT',
                                        'maintainers': ['Tom Krajnik'],
                                        'name': 'fremengrid',
                                        'repository': 'fremen',
                                        'status': 'source'},
                         'fremenserver': {'authors': ['Tom Krajnik'],
                                          'deps': set(['actionlib',
                                                       'actionlib_msgs',
                                                       'genmsg',
                                                       'message_runtime',
                                                       'roscpp']),
                                          'description': u'FremenServer is a tool for prediction of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration.',
                                          'license': 'MIT',
                                          'maintainers': ['Tom Krajnik'],
                                          'name': 'fremenserver',
                                          'repository': 'fremen',
                                          'status': 'source'},
                         'froctomap': {'authors': ['Tom Krajnik'],
                                       'deps': set(['actionlib',
                                                    'actionlib_msgs',
                                                    'genmsg',
                                                    'libfftw3',
                                                    'libpcl-all',
                                                    'libpcl-all-dev',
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
                                       'description': u'The FrOctoMap (Frequency Enhanced OctoMap) method allows for efficient volumetric representation of dynamic three-dimensional environments over long periods of time.\n  It is based on combination of a well-established 3D mapping framework called Octomaps and an idea to model environment dynamics by its frequency spectrum (FreMeN) [3].\n  The proposed method allows not only for efficient representation, but also reliable prediction of the future states of dynamic three-dimensional environments.',
                                       'license': 'MIT',
                                       'maintainers': ['Tom Krajnik'],
                                       'name': 'froctomap',
                                       'repository': 'fremen',
                                       'status': 'source'},
                         'frongo': {'authors': [],
                                    'deps': set(['fremenserver',
                                                 'mongodb',
                                                 'mongodb-dev',
                                                 'mongodb_store']),
                                    'description': u'The frongo package',
                                    'license': 'MIT',
                                    'maintainers': ['Jaime Pulido Fentanes'],
                                    'name': 'frongo',
                                    'repository': 'fremen',
                                    'status': 'source'},
                         'frongoweb': {'authors': [],
                                       'deps': set(['frongo',
                                                    'python-webpy',
                                                    'rospy']),
                                       'description': u'The frongoweb package',
                                       'license': 'MIT',
                                       'maintainers': ['Marc Hanheide'],
                                       'name': 'frongoweb',
                                       'repository': 'fremen',
                                       'status': 'source'}},
            'required_by_repositories': set([]),
            'requires_repositories': set([]),
            'status': 'source',
            'type': 'git',
            'url': 'https://github.com/strands-project/fremen.git',
            'version': 'master'},
 'iliad_sandbox': {'external_dependencies': set([]),
                   'internal_dependencies': set([]),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__iliad_sandbox__ubuntu_bionic_amd64/',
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
 'libfreenect2': {'external_dependencies': set(['cmake',
                                                'cuda_9_0',
                                                'libglfw3-dev',
                                                'libopenni2-dev',
                                                'libturbojpeg',
                                                'libusb-1.0-dev',
                                                'opencl_latest',
                                                'pkg-config']),
                  'internal_dependencies': set([]),
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__libfreenect2__ubuntu_bionic_amd64/',
                  'packages': {'libfreenect2': {'authors': [],
                                                'deps': set(['cmake',
                                                             'cuda_9_0',
                                                             'libglfw3-dev',
                                                             'libopenni2-dev',
                                                             'libturbojpeg',
                                                             'libusb-1.0-dev',
                                                             'opencl_latest',
                                                             'pkg-config']),
                                                'description': u'libfreenect2 as a ros package',
                                                'license': 'Apache 2.0',
                                                'maintainers': ['Manuel Fernandez-Carmona'],
                                                'name': 'libfreenect2',
                                                'repository': 'libfreenect2',
                                                'status': 'source'}},
                  'required_by_repositories': set([]),
                  'requires_repositories': set([]),
                  'status': 'source',
                  'type': 'git',
                  'url': 'https://github.com/LCAS/libfreenect2.git',
                  'version': 'master'},
 'marvelmind_nav_lcas': {'external_dependencies': set(['catkin',
                                                       'message_generation',
                                                       'message_runtime',
                                                       'roscpp',
                                                       'rospy',
                                                       'std_msgs',
                                                       'visualization_msgs']),
                         'internal_dependencies': set([]),
                         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__marvelmind_nav_lcas__ubuntu_bionic_amd64/',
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
                         'required_by_repositories': set([]),
                         'requires_repositories': set([]),
                         'status': 'released',
                         'type': 'git',
                         'url': 'https://github.com/LCAS/ros_marvelmind_package.git',
                         'version': 'master'},
 'persistent_topics': {'external_dependencies': set(['catkin', 'rospy']),
                       'internal_dependencies': set([]),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__persistent_topics__ubuntu_bionic_amd64/',
                       'packages': {'persistent_topics': {'authors': ['Benjamin Pelletier'],
                                                          'deps': set(['catkin',
                                                                       'rospy']),
                                                          'description': 'Persists the contents of specific latched topics between roscore invocations',
                                                          'license': 'MIT',
                                                          'maintainers': ['Marc Hanheide'],
                                                          'name': 'persistent_topics',
                                                          'repository': 'persistent_topics',
                                                          'status': 'released'}},
                       'required_by_repositories': set([]),
                       'requires_repositories': set([]),
                       'status': 'released',
                       'type': 'git',
                       'url': 'https://github.com/marc-hanheide/persistent_topics.git',
                       'version': 'develop'},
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
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__realsense_ros__ubuntu_bionic_amd64/',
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
 'robot_pose_publisher': {'external_dependencies': set(['catkin',
                                                        'geometry_msgs',
                                                        'roscpp',
                                                        'tf']),
                          'internal_dependencies': set([]),
                          'jenkins_job': None,
                          'packages': {'robot_pose_publisher': {'authors': ['Russell Toris'],
                                                                'deps': set(['catkin',
                                                                             'geometry_msgs',
                                                                             'roscpp',
                                                                             'tf']),
                                                                'description': "A Simple Node to Publish the Robot's Position Relative to the Map using TFs",
                                                                'license': 'BSD',
                                                                'maintainers': ['Russell Toris'],
                                                                'name': 'robot_pose_publisher',
                                                                'repository': 'robot_pose_publisher',
                                                                'status': 'released'}},
                          'required_by_repositories': set(['scitos_common',
                                                           'strands_webtools']),
                          'requires_repositories': set([]),
                          'status': 'released',
                          'type': 'git',
                          'url': None,
                          'version': 'master'},
 'rosduct': {'external_dependencies': set(['catkin',
                                           'message_generation',
                                           'message_runtime',
                                           'rospy',
                                           'std_msgs']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__rosduct__ubuntu_bionic_amd64/',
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
             'required_by_repositories': set([]),
             'requires_repositories': set([]),
             'status': 'released',
             'type': 'git',
             'url': 'https://github.com/LCAS/rosduct.git',
             'version': 'master'},
 'sandbox': {'external_dependencies': set(['catkin']),
             'internal_dependencies': set([]),
             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sandbox__ubuntu_bionic_amd64/',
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
 'scitos_common': {'external_dependencies': set(['catkin',
                                                 'joint_state_publisher',
                                                 'message_generation',
                                                 'robot_state_publisher',
                                                 'std_msgs']),
                   'internal_dependencies': set(['robot_pose_publisher']),
                   'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__scitos_common__ubuntu_bionic_amd64/',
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
                   'required_by_repositories': set(['strands_webtools']),
                   'requires_repositories': set(['robot_pose_publisher']),
                   'status': 'released',
                   'type': 'git',
                   'url': 'https://github.com/strands-project/scitos_common.git',
                   'version': 'indigo-devel'},
 'sentor': {'external_dependencies': set(['catkin', 'rospy', 'rostopic']),
            'internal_dependencies': set([]),
            'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sentor__ubuntu_bionic_amd64/',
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
            'required_by_repositories': set([]),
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
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sicks300__ubuntu_bionic_amd64/',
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
              'required_by_repositories': set([]),
              'requires_repositories': set([]),
              'status': 'released',
              'type': 'git',
              'url': 'https://github.com/strands-project/sicks300.git',
              'version': 'master'},
 'slackeros': {'external_dependencies': set(['message_generation',
                                             'python-requests',
                                             'python-webpy',
                                             'rospy',
                                             'sensor_msgs',
                                             'std_msgs',
                                             'std_srvs']),
               'internal_dependencies': set([]),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__slackeros__ubuntu_bionic_amd64/',
               'packages': {'slackeros': {'authors': [],
                                          'deps': set(['message_generation',
                                                       'python-requests',
                                                       'python-webpy',
                                                       'rospy',
                                                       'sensor_msgs',
                                                       'std_msgs',
                                                       'std_srvs']),
                                          'description': u'The slackeros package',
                                          'license': 'MIT',
                                          'maintainers': ['Marc Hanheide'],
                                          'name': 'slackeros',
                                          'repository': 'slackeros',
                                          'status': 'source'}},
               'required_by_repositories': set([]),
               'requires_repositories': set([]),
               'status': 'source',
               'type': 'git',
               'url': 'https://github.com/marc-hanheide/slackeros.git',
               'version': 'master'},
 'snap_cart': {'external_dependencies': set(['actionlib_msgs',
                                             'boost',
                                             'camera_info_manager',
                                             'diagnostic_updater',
                                             'ffmpeg',
                                             'fiducial_slam',
                                             'gazebo_plugins',
                                             'gazebo_ros',
                                             'geometry_msgs',
                                             'image_transport',
                                             'joy',
                                             'kdl_parser',
                                             'kobuki_msgs',
                                             'message_generation',
                                             'message_runtime',
                                             'nav_msgs',
                                             'p2os_driver',
                                             'p2os_msgs',
                                             'robot_state_publisher',
                                             'rosbridge_library',
                                             'roscpp',
                                             'rospy',
                                             'rqt_robot_dashboard',
                                             'rviz',
                                             'sensor_msgs',
                                             'std_msgs',
                                             'std_srvs',
                                             'tf',
                                             'urdf',
                                             'v4l-utils',
                                             'whycon_ros',
                                             'xacro',
                                             'yocs_cmd_vel_mux']),
               'internal_dependencies': set([]),
               'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__snap_cart__ubuntu_bionic_amd64/',
               'packages': {'cart_ros_driver': {'authors': [],
                                                'deps': set(['geometry_msgs',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'nav_msgs',
                                                             'roscpp',
                                                             'rospy',
                                                             'std_msgs']),
                                                'description': u'The cart_ros_driver package',
                                                'license': 'TODO',
                                                'maintainers': ['Marc Hanheide'],
                                                'name': 'cart_ros_driver',
                                                'repository': 'snap_cart',
                                                'status': 'source'},
                            'kobuki_dashboard': {'authors': ["Ze'ev Klapow",
                                                             'Marcus Liebhardt'],
                                                 'deps': set(['kobuki_msgs',
                                                              'rospy',
                                                              'rqt_robot_dashboard']),
                                                 'description': u'The Kobuki dashboard is a RQT-based plug-in for visualising data from Kobuki and giving easy access\n    to basic functionalities.',
                                                 'license': 'BSD',
                                                 'maintainers': ['Marc Hanheide'],
                                                 'name': 'kobuki_dashboard',
                                                 'repository': 'snap_cart',
                                                 'status': 'source'},
                            'kobuki_description': {'authors': ['Daniel Stonier',
                                                               'Marcus Liebhardt',
                                                               'Younghun Ju'],
                                                   'deps': set(['urdf',
                                                                'xacro']),
                                                   'description': u'Description of the Kobuki model.\n      Provides the model description of Kobuki for simulation and visualisation. The files in this \n      package are parsed and used by a variety of other components. Most users will not interact directly\n      with this package.\n      \n      WARNING: This package is disabled because it cannot be catkinized by now, as xacro dependency is not\n      catkin still. In the interim we use a unary pre-catkin stack named kobuki_description.',
                                                   'license': 'BSD',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'kobuki_description',
                                                   'repository': 'snap_cart',
                                                   'status': 'source'},
                            'kobuki_desktop': {'authors': ['Marcus Liebhardt'],
                                               'deps': set(['kobuki_dashboard',
                                                            'kobuki_gazebo',
                                                            'kobuki_gazebo_plugins',
                                                            'kobuki_rviz_launchers']),
                                               'description': u'Visualisation and simulation tools for Kobuki',
                                               'license': 'BSD',
                                               'maintainers': ['Marc Hanheide'],
                                               'name': 'kobuki_desktop',
                                               'repository': 'snap_cart',
                                               'status': 'source'},
                            'kobuki_gazebo': {'authors': ['Marcus Liebhardt'],
                                              'deps': set(['gazebo_plugins',
                                                           'gazebo_ros',
                                                           'kobuki_description',
                                                           'kobuki_gazebo_plugins',
                                                           'robot_state_publisher',
                                                           'yocs_cmd_vel_mux']),
                                              'description': u'Kobuki simulation for Gazebo',
                                              'license': 'BSD',
                                              'maintainers': ['Marc Hanheide'],
                                              'name': 'kobuki_gazebo',
                                              'repository': 'snap_cart',
                                              'status': 'source'},
                            'kobuki_gazebo_plugins': {'authors': ['Marcus Liebhardt'],
                                                      'deps': set(['boost',
                                                                   'gazebo_plugins',
                                                                   'gazebo_ros',
                                                                   'geometry_msgs',
                                                                   'kobuki_msgs',
                                                                   'nav_msgs',
                                                                   'roscpp',
                                                                   'sensor_msgs',
                                                                   'std_msgs',
                                                                   'tf']),
                                                      'description': u'Kobuki-specific ROS plugins for Gazebo',
                                                      'license': 'BSD',
                                                      'maintainers': ['Marc Hanheide'],
                                                      'name': 'kobuki_gazebo_plugins',
                                                      'repository': 'snap_cart',
                                                      'status': 'source'},
                            'kobuki_rviz_launchers': {'authors': ['Marcus Liebhardt'],
                                                      'deps': set(['rviz']),
                                                      'description': u'The kobuki_rviz_launchers package',
                                                      'license': 'BSD',
                                                      'maintainers': ['Marc Hanheide'],
                                                      'name': 'kobuki_rviz_launchers',
                                                      'repository': 'snap_cart',
                                                      'status': 'source'},
                            'mqtt_bridge': {'authors': ['Junya Hayashi'],
                                            'deps': set(['rosbridge_library',
                                                         'rospy',
                                                         'std_msgs']),
                                            'description': u'The mqtt_bridge package',
                                            'license': 'MIT',
                                            'maintainers': ['Marc Hanheide'],
                                            'name': 'mqtt_bridge',
                                            'repository': 'snap_cart',
                                            'status': 'source'},
                            'obstacle_avoidance': {'authors': [],
                                                   'deps': set(['actionlib_msgs',
                                                                'message_generation',
                                                                'message_runtime',
                                                                'rospy',
                                                                'std_msgs']),
                                                   'description': u'The obstacle_avoidance package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'obstacle_avoidance',
                                                   'repository': 'snap_cart',
                                                   'status': 'source'},
                            'obstacle_detection': {'authors': [],
                                                   'deps': set(['rospy',
                                                                'std_msgs']),
                                                   'description': u'The obstacle_detection package',
                                                   'license': 'TODO',
                                                   'maintainers': ['Marc Hanheide'],
                                                   'name': 'obstacle_detection',
                                                   'repository': 'snap_cart',
                                                   'status': 'source'},
                            'p2os_urdf': {'authors': ['Hunter L. Allen',
                                                      'David Feil-Seifer',
                                                      'Brian Gerkey',
                                                      'Kasper Stoy',
                                                      'Richard Vaughan',
                                                      'Andrew Howard',
                                                      'Tucker Hermans',
                                                      'ActivMedia Robotics LLC',
                                                      'MobileRobots Inc.'],
                                          'deps': set(['geometry_msgs',
                                                       'kdl_parser',
                                                       'p2os_driver',
                                                       'p2os_msgs',
                                                       'sensor_msgs',
                                                       'std_msgs',
                                                       'tf',
                                                       'urdf']),
                                          'description': u'URDF file descriptions for P2OS/ARCOS robot',
                                          'license': 'BSD',
                                          'maintainers': ['Marc Hanheide'],
                                          'name': 'p2os_urdf',
                                          'repository': 'snap_cart',
                                          'status': 'source'},
                            'snap_simulation': {'authors': [],
                                                'deps': set(['actionlib_msgs',
                                                             'message_generation',
                                                             'message_runtime',
                                                             'rospy',
                                                             'std_msgs']),
                                                'description': u'The snap_simulation package',
                                                'license': 'TODO',
                                                'maintainers': ['Marc Hanheide'],
                                                'name': 'snap_simulation',
                                                'repository': 'snap_cart',
                                                'status': 'source'},
                            'snap_teleop': {'authors': [],
                                            'deps': set(['diagnostic_updater',
                                                         'geometry_msgs',
                                                         'joy',
                                                         'roscpp',
                                                         'sensor_msgs',
                                                         'std_msgs']),
                                            'description': u'The snap_teleop package',
                                            'license': 'TODO',
                                            'maintainers': ['Marc Hanheide'],
                                            'name': 'snap_teleop',
                                            'repository': 'snap_cart',
                                            'status': 'source'},
                            'usb_cam': {'authors': ['Benjamin Pitzer'],
                                        'deps': set(['camera_info_manager',
                                                     'ffmpeg',
                                                     'image_transport',
                                                     'roscpp',
                                                     'sensor_msgs',
                                                     'std_msgs',
                                                     'std_srvs',
                                                     'v4l-utils']),
                                        'description': u'A ROS Driver for V4L USB Cameras',
                                        'license': 'BSD',
                                        'maintainers': ['Marc Hanheide',
                                                        'Marc Hanheide'],
                                        'name': 'usb_cam',
                                        'repository': 'snap_cart',
                                        'status': 'source'},
                            'whycon_loc': {'authors': ['Marc Hanheide'],
                                           'deps': set(['fiducial_slam',
                                                        'whycon_ros']),
                                           'description': u'The whycon_loc package',
                                           'license': 'TODO',
                                           'maintainers': ['Marc Hanheide'],
                                           'name': 'whycon_loc',
                                           'repository': 'snap_cart',
                                           'status': 'source'}},
               'required_by_repositories': set([]),
               'requires_repositories': set([]),
               'status': 'source',
               'type': 'git',
               'url': 'https://github.com/LCAS/snap_cart.git',
               'version': 'melodic-devel'},
 'spencer_people_tracking': {'external_dependencies': set(['angles',
                                                           'atlas',
                                                           'camera_calibration_parsers',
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
                                                           'libopencv-dev',
                                                           'libqt4',
                                                           'libqt4-dev',
                                                           'libsvm-dev',
                                                           'map_server',
                                                           'message_filters',
                                                           'message_generation',
                                                           'message_runtime',
                                                           'nav_msgs',
                                                           'nodelet',
                                                           'openni2_launch',
                                                           'pcl_conversions',
                                                           'python-numpy',
                                                           'python-scipy',
                                                           'qt4-qmake',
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
                             'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__spencer_people_tracking__ubuntu_bionic_amd64/',
                             'packages': {'pcl_people_detector': {'authors': ['Matteo Munaro',
                                                                              'Timm Linder',
                                                                              'Timm Linder'],
                                                                  'deps': set(['cmake_modules',
                                                                               'eigen_conversions',
                                                                               'libopencv-dev',
                                                                               'pcl_conversions',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'spencer_tracking_msgs',
                                                                               'spencer_vision_msgs',
                                                                               'tf_conversions',
                                                                               'visualization_msgs']),
                                                                  'description': u'ROS wrapper for the ground-based people detector from the PCL library, based upon the implementation provided by M. Munaro, F. Basso and E. Menegatti. &quot;Tracking people within groups with RGB-D data&quot;. In Proceedings of the International Conference on Intelligent Robots and Systems (IROS) 2012, Vilamoura (Portugal), 2012.',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'pcl_people_detector',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'source'},
                                          'rwth_ground_hog': {'authors': ['Christian Dondrup',
                                                                          'Dennis Mitzel'],
                                                              'deps': set(['image_transport',
                                                                           'libqt4-dev',
                                                                           'message_filters',
                                                                           'roscpp',
                                                                           'roslib',
                                                                           'rospy',
                                                                           'rwth_perception_people_msgs',
                                                                           'spencer_diagnostics',
                                                                           'spencer_tracking_msgs',
                                                                           'std_msgs']),
                                                              'description': u'The ground_hog package',
                                                              'license': 'GPLv3',
                                                              'maintainers': ['Christian Dondrup'],
                                                              'name': 'rwth_ground_hog',
                                                              'repository': 'spencer_people_tracking',
                                                              'status': 'source'},
                                          'rwth_ground_plane': {'authors': ['Christian Dondrup',
                                                                            'Dennis Mitzel'],
                                                                'deps': set(['cv_bridge',
                                                                             'image_transport',
                                                                             'message_filters',
                                                                             'roscpp',
                                                                             'roslib',
                                                                             'rwth_perception_people_msgs',
                                                                             'sensor_msgs',
                                                                             'spencer_diagnostics',
                                                                             'std_msgs',
                                                                             'tf']),
                                                                'description': u'The rwth_ground_plane package',
                                                                'license': 'BSD',
                                                                'maintainers': ['Dennis Mitzel',
                                                                                'Christian Dondrup'],
                                                                'name': 'rwth_ground_plane',
                                                                'repository': 'spencer_people_tracking',
                                                                'status': 'source'},
                                          'rwth_perception_people_msgs': {'authors': ['Christian Dondrup',
                                                                                      'Dennis Mitzel'],
                                                                          'deps': set(['geometry_msgs',
                                                                                       'message_generation',
                                                                                       'roslib',
                                                                                       'std_msgs']),
                                                                          'description': u'The rwth_perception_people_msgs package',
                                                                          'license': 'BSD',
                                                                          'maintainers': ['Christian Dondrup'],
                                                                          'name': 'rwth_perception_people_msgs',
                                                                          'repository': 'spencer_people_tracking',
                                                                          'status': 'source'},
                                          'rwth_upper_body_detector': {'authors': ['Christian Dondrup',
                                                                                   'Dennis Mitzel'],
                                                                       'deps': set(['cv_bridge',
                                                                                    'geometry_msgs',
                                                                                    'image_transport',
                                                                                    'libqt4-dev',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rwth_perception_people_msgs',
                                                                                    'sensor_msgs',
                                                                                    'spencer_diagnostics',
                                                                                    'spencer_tracking_msgs',
                                                                                    'std_msgs']),
                                                                       'description': u'The upper_body_detector package',
                                                                       'license': 'Academic/research use only',
                                                                       'maintainers': ['Stefan Breuers'],
                                                                       'name': 'rwth_upper_body_detector',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'source'},
                                          'spencer_bagfile_tools': {'authors': [],
                                                                    'deps': set(['camera_calibration_parsers',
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
                                                                    'description': u'spencer_bagfile_tools',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'spencer_bagfile_tools',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'source'},
                                          'spencer_control_msgs': {'authors': ['Timm Linder'],
                                                                   'deps': set(['message_generation',
                                                                                'message_runtime',
                                                                                'roscpp',
                                                                                'roslib',
                                                                                'std_msgs']),
                                                                   'description': u'Messages used for controlling the SPENCER robot platform.',
                                                                   'license': 'BSD',
                                                                   'maintainers': ['Timm Linder'],
                                                                   'name': 'spencer_control_msgs',
                                                                   'repository': 'spencer_people_tracking',
                                                                   'status': 'source'},
                                          'spencer_detected_person_association': {'authors': [],
                                                                                  'deps': set(['cmake_modules',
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
                                                                                  'description': u'Provides C++ nodelets for fusing spencer_tracking_msgs/DetectedPersons messages output\n    by different detectors, associating detected persons with tracked persons, and associating persons detected by a\n    single detector with fused detections in the form of spencer_tracking_msgs/CompositeDetectedPersons messages.',
                                                                                  'license': 'BSD',
                                                                                  'maintainers': ['Timm Linder'],
                                                                                  'name': 'spencer_detected_person_association',
                                                                                  'repository': 'spencer_people_tracking',
                                                                                  'status': 'source'},
                                          'spencer_detected_person_conversion': {'authors': [],
                                                                                 'deps': set(['roslib',
                                                                                              'rospy',
                                                                                              'spencer_tracking_msgs']),
                                                                                 'description': u'Converter scripts for converting geometry_msgs/PoseArray or people_msgs/PositionMeasurementArray\n    to spencer_tracking_msgs/DetectedPersons, and vice versa.',
                                                                                 'license': 'BSD',
                                                                                 'maintainers': ['Timm Linder'],
                                                                                 'name': 'spencer_detected_person_conversion',
                                                                                 'repository': 'spencer_people_tracking',
                                                                                 'status': 'source'},
                                          'spencer_diagnostics': {'authors': ['Timm Linder'],
                                                                  'deps': set(['diagnostic_msgs',
                                                                               'diagnostic_updater',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'spencer_control_msgs',
                                                                               'tf']),
                                                                  'description': u'Easy-to-use diagnostic tools (e.g. MonitoredPublisher) that publish diagnostic_msgs/DiagnosticArray messages which can be processed\n    by diagnostic_aggregator and displayed by rqt_runtime_monitor or rqt_robot_monitor.',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'spencer_diagnostics',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'source'},
                                          'spencer_group_tracking': {'authors': ['Timm Linder'],
                                                                     'deps': set(['atlas',
                                                                                  'python-numpy',
                                                                                  'python-scipy',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'rospy',
                                                                                  'spencer_social_relation_msgs',
                                                                                  'spencer_tracking_msgs',
                                                                                  'tf']),
                                                                     'description': u'SPENCER components for tracking groups of persons',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'spencer_group_tracking',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'source'},
                                          'spencer_human_attribute_msgs': {'authors': ['Timm Linder'],
                                                                           'deps': set(['message_generation',
                                                                                        'message_runtime',
                                                                                        'roscpp',
                                                                                        'roslib',
                                                                                        'std_msgs']),
                                                                           'description': u'Messages used for Human Attribute Recognition',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_human_attribute_msgs',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'spencer_leg_detector_wrapper': {'authors': ['Timm Linder'],
                                                                           'deps': set(['roslib']),
                                                                           'description': u'Wrapper that integrates the leg_detector from wg-perception into the SPENCER people tracking framework.\n    The leg_detector needs to be installed separately from https://github.com/wg-perception/people.',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_leg_detector_wrapper',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'spencer_people_tracking_full': {'authors': [],
                                                                           'deps': set(['pcl_people_detector',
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
                                                                           'description': u'A metapackage which depends on all subpackages of the SPENCER People Tracking Framework.',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_people_tracking_full',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'spencer_people_tracking_launch': {'authors': ['Timm Linder',
                                                                                         'Stefan Breuers'],
                                                                             'deps': set(['jsk_rviz_plugins',
                                                                                          'map_server',
                                                                                          'openni2_launch',
                                                                                          'roslib',
                                                                                          'spencer_detected_person_association',
                                                                                          'spencer_tracking_rviz_plugin',
                                                                                          'srl_nearest_neighbor_tracker']),
                                                                             'description': u'Launch files for multi-modal people tracking on the SPENCER robot platform',
                                                                             'license': 'BSD',
                                                                             'maintainers': ['Timm Linder'],
                                                                             'name': 'spencer_people_tracking_launch',
                                                                             'repository': 'spencer_people_tracking',
                                                                             'status': 'source'},
                                          'spencer_perception_mocks': {'authors': [],
                                                                       'deps': set(['geometry_msgs',
                                                                                    'python-numpy',
                                                                                    'python-scipy',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'sensor_msgs',
                                                                                    'spencer_human_attribute_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'spencer_vision_msgs',
                                                                                    'std_msgs']),
                                                                       'description': u'Perception Mock components for SPENCER',
                                                                       'license': 'BSD',
                                                                       'maintainers': ['Dr. Mock'],
                                                                       'name': 'spencer_perception_mocks',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'source'},
                                          'spencer_social_relation_msgs': {'authors': ['Timm Linder'],
                                                                           'deps': set(['geometry_msgs',
                                                                                        'message_generation',
                                                                                        'message_runtime',
                                                                                        'nav_msgs',
                                                                                        'roscpp',
                                                                                        'roslib',
                                                                                        'sensor_msgs',
                                                                                        'std_msgs']),
                                                                           'description': u'Messages used for Social Activity Detection and Social Relation Analysis',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_social_relation_msgs',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'spencer_social_relations': {'authors': [],
                                                                       'deps': set(['cmake_modules',
                                                                                    'eigen_conversions',
                                                                                    'libsvm-dev',
                                                                                    'python-numpy',
                                                                                    'python-scipy',
                                                                                    'roscpp',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'spencer_social_relation_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'tf']),
                                                                       'description': u'Calculates various kinds of spencer_social_relation_msgs/SocialRelations from spencer_tracking_msgs/TrackedPersons',
                                                                       'license': 'BSD',
                                                                       'maintainers': ['Timm Linder'],
                                                                       'name': 'spencer_social_relations',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'source'},
                                          'spencer_tracking_metrics': {'authors': ['Timm Linder',
                                                                                   'Fabian Girrbach',
                                                                                   'Other authors (for actual CLEAR MOT and OSPA implementations)'],
                                                                       'deps': set(['message_filters',
                                                                                    'roslib',
                                                                                    'rospy',
                                                                                    'sensor_msgs',
                                                                                    'spencer_tracking_msgs',
                                                                                    'tf']),
                                                                       'description': u'Wrappers for CLEAR MOT and OSPA (multi-object tracking) metrics which use the SPENCER message definitions',
                                                                       'license': 'For research use only (PyMot licensing is unclear)',
                                                                       'maintainers': ['Timm Linder'],
                                                                       'name': 'spencer_tracking_metrics',
                                                                       'repository': 'spencer_people_tracking',
                                                                       'status': 'source'},
                                          'spencer_tracking_msgs': {'authors': ['Timm Linder',
                                                                                'Stefan Breuers',
                                                                                'Lucas Beyer'],
                                                                    'deps': set(['geometry_msgs',
                                                                                 'message_generation',
                                                                                 'message_runtime',
                                                                                 'roscpp',
                                                                                 'roslib',
                                                                                 'std_msgs']),
                                                                    'description': u'Messages used for Person Detection and Tracking',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder',
                                                                                    'Stefan Breuers',
                                                                                    'Lucas Beyer'],
                                                                    'name': 'spencer_tracking_msgs',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'source'},
                                          'spencer_tracking_rviz_plugin': {'authors': ['Timm Linder'],
                                                                           'deps': set(['roslib',
                                                                                        'rviz',
                                                                                        'spencer_human_attribute_msgs',
                                                                                        'spencer_social_relation_msgs',
                                                                                        'spencer_tracking_msgs']),
                                                                           'description': u'RViz plugin for visualizing tracked and detected persons and groups',
                                                                           'license': 'BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'spencer_tracking_rviz_plugin',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'spencer_tracking_utils': {'authors': [],
                                                                     'deps': set(['cmake_modules',
                                                                                  'eigen_conversions',
                                                                                  'nav_msgs',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'rospy',
                                                                                  'spencer_tracking_msgs',
                                                                                  'tf']),
                                                                     'description': u'Utilities for filtering spencer_tracking_msgs/TrackedPersons output of a person tracker',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'spencer_tracking_utils',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'source'},
                                          'spencer_vision_msgs': {'authors': ['Timm Linder',
                                                                              'Stefan Breuers',
                                                                              'Lucas Beyer'],
                                                                  'deps': set(['geometry_msgs',
                                                                               'message_generation',
                                                                               'message_runtime',
                                                                               'roscpp',
                                                                               'roslib',
                                                                               'sensor_msgs',
                                                                               'std_msgs']),
                                                                  'description': u'Messages used for Vision-related tasks in SPENCER',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Lucas Beyer',
                                                                                  'Stefan Breuers',
                                                                                  'Timm Linder'],
                                                                  'name': 'spencer_vision_msgs',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'source'},
                                          'srl_laser_detectors': {'authors': ['Matthias Luber',
                                                                              'Kai O. Arras',
                                                                              'Timm Linder'],
                                                                  'deps': set(['eigen_conversions',
                                                                               'libopencv-dev',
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
                                                                  'description': u'Person detectors for laser range data',
                                                                  'license': 'BSD',
                                                                  'maintainers': ['Timm Linder'],
                                                                  'name': 'srl_laser_detectors',
                                                                  'repository': 'spencer_people_tracking',
                                                                  'status': 'source'},
                                          'srl_laser_features': {'authors': ['Kai O. Arras',
                                                                             'Matthias Luber',
                                                                             'Timm Linder'],
                                                                 'deps': set(['eigen_conversions',
                                                                              'roscpp',
                                                                              'roslib']),
                                                                 'description': u"Features that can be calculated on segments of laser range data, based upon the features described in Matthias Luber's PhD thesis",
                                                                 'license': 'BSD',
                                                                 'maintainers': ['Timm Linder'],
                                                                 'name': 'srl_laser_features',
                                                                 'repository': 'spencer_people_tracking',
                                                                 'status': 'source'},
                                          'srl_laser_segmentation': {'authors': ['Matthias Luber',
                                                                                 'Timm Linder'],
                                                                     'deps': set(['eigen_conversions',
                                                                                  'message_generation',
                                                                                  'message_runtime',
                                                                                  'roscpp',
                                                                                  'roslib',
                                                                                  'sensor_msgs',
                                                                                  'spencer_tracking_msgs',
                                                                                  'std_msgs',
                                                                                  'visualization_msgs']),
                                                                     'description': u'Messages and algorithms + ROS nodes for segmentation and annotation of laserscans',
                                                                     'license': 'BSD',
                                                                     'maintainers': ['Timm Linder'],
                                                                     'name': 'srl_laser_segmentation',
                                                                     'repository': 'spencer_people_tracking',
                                                                     'status': 'source'},
                                          'srl_nearest_neighbor_tracker': {'authors': ['Timm Linder',
                                                                                       'Fabian Girrbach'],
                                                                           'deps': set(['angles',
                                                                                        'cmake_modules',
                                                                                        'eigen_conversions',
                                                                                        'roslib',
                                                                                        'spencer_diagnostics',
                                                                                        'spencer_tracking_msgs',
                                                                                        'srl_laser_segmentation',
                                                                                        'tf',
                                                                                        'tf_conversions']),
                                                                           'description': u'Nearest-neighbor person tracker',
                                                                           'license': 'BSD',
                                                                           'maintainers': ['Timm Linder'],
                                                                           'name': 'srl_nearest_neighbor_tracker',
                                                                           'repository': 'spencer_people_tracking',
                                                                           'status': 'source'},
                                          'srl_tracking_exporter': {'authors': ['Timm Linder'],
                                                                    'deps': set(['eigen_conversions',
                                                                                 'message_generation',
                                                                                 'roslib',
                                                                                 'rospy',
                                                                                 'spencer_tracking_msgs',
                                                                                 'tf',
                                                                                 'tf_conversions']),
                                                                    'description': u'Various exporters e.g. for SVG renderings',
                                                                    'license': 'BSD',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'srl_tracking_exporter',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'source'},
                                          'srl_tracking_logfile_import': {'authors': ['Timm Linder'],
                                                                          'deps': set(['roslib',
                                                                                       'rospy',
                                                                                       'srl_laser_segmentation',
                                                                                       'tf']),
                                                                          'description': u'Imports old CARMEN logfiles containing laser scans and annotations, and allows\n     to publish them as ROS topics',
                                                                          'license': 'BSD',
                                                                          'maintainers': ['Timm Linder'],
                                                                          'name': 'srl_tracking_logfile_import',
                                                                          'repository': 'spencer_people_tracking',
                                                                          'status': 'source'},
                                          'track_annotation_tool': {'authors': ['Timm Linder'],
                                                                    'deps': set(['libqt4',
                                                                                 'libqt4-dev',
                                                                                 'qt4-qmake',
                                                                                 'roslib',
                                                                                 'rqt_gui',
                                                                                 'rqt_gui_py',
                                                                                 'rviz',
                                                                                 'spencer_human_attribute_msgs',
                                                                                 'spencer_tracking_msgs']),
                                                                    'description': u'Standalone tool and supplementary RViz plugin for annotating person tracks',
                                                                    'license': 'BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane)',
                                                                    'maintainers': ['Timm Linder'],
                                                                    'name': 'track_annotation_tool',
                                                                    'repository': 'spencer_people_tracking',
                                                                    'status': 'source'},
                                          'video_to_bagfile': {'authors': [],
                                                               'deps': set(['cv_bridge',
                                                                            'image_transport',
                                                                            'rosbag',
                                                                            'roscpp',
                                                                            'roslib',
                                                                            'rospy']),
                                                               'description': u'Converts video files (e.g. *.mov, *.avi) into ROS bagfiles.',
                                                               'license': 'BSD',
                                                               'maintainers': ['Timm Linder'],
                                                               'name': 'video_to_bagfile',
                                                               'repository': 'spencer_people_tracking',
                                                               'status': 'source'}},
                             'required_by_repositories': set([]),
                             'requires_repositories': set([]),
                             'status': 'source',
                             'type': 'git',
                             'url': 'https://github.com/LCAS/spencer_people_tracking.git',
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
                        'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__steering_functions__ubuntu_bionic_amd64/',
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
                        'required_by_repositories': set([]),
                        'requires_repositories': set([]),
                        'status': 'released',
                        'type': 'git',
                        'url': 'https://github.com/iliad-project/steering_functions.git',
                        'version': 'iliad'},
 'strands_webtools': {'external_dependencies': set(['rosapi',
                                                    'rosauth',
                                                    'rosbridge_library',
                                                    'rosbridge_server',
                                                    'tf2_web_republisher',
                                                    'web_video_server']),
                      'internal_dependencies': set(['robot_pose_publisher',
                                                    'scitos_description']),
                      'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__strands_webtools__ubuntu_bionic_amd64/',
                      'packages': {'strands_webtools': {'authors': ['Lars Kunze',
                                                                    'Nick Hawes',
                                                                    'Marc Hanheide'],
                                                        'deps': set(['robot_pose_publisher',
                                                                     'rosapi',
                                                                     'rosauth',
                                                                     'rosbridge_library',
                                                                     'rosbridge_server',
                                                                     'scitos_description',
                                                                     'tf2_web_republisher',
                                                                     'web_video_server']),
                                                        'description': u'Remote control our robots via a browser',
                                                        'license': 'BSD',
                                                        'maintainers': ['Lars Kunze'],
                                                        'name': 'strands_webtools',
                                                        'repository': 'strands_webtools',
                                                        'status': 'source'}},
                      'required_by_repositories': set([]),
                      'requires_repositories': set(['robot_pose_publisher',
                                                    'scitos_common']),
                      'status': 'source',
                      'type': 'git',
                      'url': 'https://github.com/strands-project/strands_webtools.git',
                      'version': 'kinetic-devel'},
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
                                            'gazebo_plugins',
                                            'gazebo_ros',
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
              'internal_dependencies': set([]),
              'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__thorvald__ubuntu_bionic_amd64/',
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
                                                             'gazebo_ros',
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
                                                                 'gazebo_ros',
                                                                 'robot_state_publisher',
                                                                 'roscpp',
                                                                 'rospy',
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
                                                                    'gazebo_plugins',
                                                                    'gazebo_ros',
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
              'required_by_repositories': set([]),
              'requires_repositories': set([]),
              'status': 'released',
              'type': 'git',
              'url': 'https://github.com/LCAS/Thorvald.git',
              'version': 'melodic-devel'},
 'twitter_bootstrap': {'external_dependencies': set([]),
                       'internal_dependencies': set([]),
                       'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__twitter_bootstrap__ubuntu_bionic_amd64/',
                       'packages': {'twitter_bootstrap': {'authors': [],
                                                          'deps': set([]),
                                                          'description': u'This package contains the source for Bootstrap and exposes it to catkin in a way that makes it useable within ROS nodes which create webpages. All code under bootstrap is licensed and authored according to the original documentation of that package.',
                                                          'license': 'MIT',
                                                          'maintainers': ['Nick Hawes'],
                                                          'name': 'twitter_bootstrap',
                                                          'repository': 'twitter_bootstrap',
                                                          'status': 'source'}},
                       'required_by_repositories': set([]),
                       'requires_repositories': set([]),
                       'status': 'source',
                       'type': 'git',
                       'url': 'https://github.com/strands-project/twitter_bootstrap.git',
                       'version': 'master'},
 'um7': {'external_dependencies': set(['message_generation',
                                       'message_runtime',
                                       'roscpp',
                                       'sensor_msgs',
                                       'serial']),
         'internal_dependencies': set([]),
         'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__um7__ubuntu_bionic_amd64/',
         'packages': {'um7': {'authors': ['Mike Purvis', 'Alex Brown'],
                              'deps': set(['message_generation',
                                           'message_runtime',
                                           'roscpp',
                                           'sensor_msgs',
                                           'serial']),
                              'description': u'The um7 package provides a C++ implementation of the CH Robotics serial protocol, and a\n    corresponding ROS node for publishing standard ROS orientation topics from a UM7.',
                              'license': 'BSD',
                              'maintainers': ['Daniel Miller',
                                              'Tony Baltovski'],
                              'name': 'um7',
                              'repository': 'um7',
                              'status': 'source'}},
         'required_by_repositories': set([]),
         'requires_repositories': set([]),
         'status': 'source',
         'type': 'git',
         'url': 'https://github.com/LCAS/um7.git',
         'version': 'indigo-devel'},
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
                  'jenkins_job': 'https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__velodyne_oru__ubuntu_bionic_amd64/',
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
                  'required_by_repositories': set([]),
                  'requires_repositories': set([]),
                  'status': 'released',
                  'type': 'git',
                  'url': 'https://github.com/dan11003/velodyne_pointcloud_oru',
                  'version': 'master'}}
This is an overview of repositories and packages that form part of the distribution. _This page is autogenerated for ROS distribution `melodic`._

_Dependency Graph (download as [PDF](repos-melodic.pdf))_
[![repos](repos-melodic.svg)](repos-melodic.svg)

## Install released packages
See the [documentation](https://github.com/LCAS/rosdistro/wiki#using-the-l-cas-repository-if-you-just-want-to-use-our-software) to enable the Ubuntu repositories to be ready to install binary releases. To install all packages documented here, simply run 

```
sudo apt install <PACKAGENAME>
```

after having enabled the repositories.

---

# acado
Source Code: https://github.com/LCAS/acado.git (branch: `stable`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__acado__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__acado__ubuntu_bionic_amd64/)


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
| [`acado`](apt://ros-melodic-acado): _ACADO Toolkit_ | Marc Hanheide |  | LGPLv3 |
---

# bayes_tracking
Source Code: https://github.com/LCAS/bayestracking.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__bayes_tracking__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__bayes_tracking__ubuntu_bionic_amd64/)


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
| [`bayes_tracking`](apt://ros-melodic-bayes-tracking): _The bayestracking package uses extended or unscented Kalman filters to track movement. The constant velocity model has been designed to track the movement of people in cartesian space in particular._ | Christian Dondrup, Marc Hanheide | Nicola Bellotto | MIT |
---

# catkin_simple
Source Code: https://github.com/LCAS/catkin_simple.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__catkin_simple__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__catkin_simple__ubuntu_bionic_amd64/)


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
| [`catkin_simple`](apt://ros-melodic-catkin-simple): _catkin, simpler_ | Marc Hanheide | William Woodall, Dirk Thomas | BSD |
---

# franka_ros_lcas
Source Code: https://github.com/LCAS/franka_ros.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__franka_ros_lcas__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__franka_ros_lcas__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: franka_ros_lcas
    uri: https://github.com/LCAS/franka_ros.git
    version: kinetic-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `franka_ros`: _franka_ros is a metapackage for all Franka Emika ROS packages_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_example_controllers`: _franka_example_controllers provides example code for controlling Franka Emika research robots with ros_control_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_visualization`: _This package contains visualization tools for Franka Emika._ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_description`: _franka_description contains URDF files and meshes of Franka Emika robots_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_hw`: _franka_hw provides hardware interfaces for using Franka Emika research robots with ros_control_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_control`: _franka_control provides a hardware node to control a Franka Emika research robot_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_msgs`: _franka_msgs provides messages specific to Franka Emika research robots_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
| `franka_gripper`: _This package implements the franka gripper of type Franka Hand for the use in ros_ | Riccardo Polvara, Mohamed Sorour, Marc Hanheide | Franka Emika GmbH | Apache 2.0 |
---

# fremen
Source Code: https://github.com/strands-project/fremen.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__fremen__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__fremen__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: fremen
    uri: https://github.com/strands-project/fremen.git
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `fremengrid`: _Frequency Map Enhanced 3D occupancy grid - non uniform Fourier transform version_ | Tom Krajnik | Tom Krajnik | MIT |
| `frongo`: _The frongo package_ | Jaime Pulido Fentanes |  | MIT |
| `fremen2dgrid`: _Fremen2dgrid is a tool for prediction of cells' occupancy of 2d grids based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| `fremenarray`: _FremenArray is a tool for prediction of large arrays of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| `fremenserver`: _FremenServer is a tool for prediction of binary states based on non-uniform Fourier Transform. It uses the frequency spectrum analysis to identify reoccuring patterns in temporal sequences of binary states and represents the probability of these states in an analythical form as a combination of harmonic functions. This allows to learn long-term dynamics of the environment and use the learned experience to predict states of the world models used in mobile robotics. This ability is beneficial for tasks like self-localization, object search, path planning, anomaly detection and exploration._ | Tom Krajnik | Tom Krajnik | MIT |
| `frongoweb`: _The frongoweb package_ | Marc Hanheide |  | MIT |
| `froctomap`: _The FrOctoMap (Frequency Enhanced OctoMap) method allows for efficient volumetric representation of dynamic three-dimensional environments over long periods of time.
  It is based on combination of a well-established 3D mapping framework called Octomaps and an idea to model environment dynamics by its frequency spectrum (FreMeN) [3].
  The proposed method allows not only for efficient representation, but also reliable prediction of the future states of dynamic three-dimensional environments._ | Tom Krajnik | Tom Krajnik | MIT |
---

# iliad_sandbox
Source Code: https://gitsvn-nt.oru.se/iliad/software/private_sandbox.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__iliad_sandbox__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__iliad_sandbox__ubuntu_bionic_amd64/)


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

# libfreenect2
Source Code: https://github.com/LCAS/libfreenect2.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__libfreenect2__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__libfreenect2__ubuntu_bionic_amd64/)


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
| `libfreenect2`: _libfreenect2 as a ros package_ | Manuel Fernandez-Carmona |  | Apache 2.0 |
---

# marvelmind_nav_lcas
Source Code: https://github.com/LCAS/ros_marvelmind_package.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__marvelmind_nav_lcas__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__marvelmind_nav_lcas__ubuntu_bionic_amd64/)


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
| [`marvelmind_nav`](apt://ros-melodic-marvelmind-nav): _Marvelmind local navigation system_ | Marc Hanheide | smoker77 | BSD |
---

# persistent_topics
Source Code: https://github.com/marc-hanheide/persistent_topics.git (branch: `develop`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__persistent_topics__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__persistent_topics__ubuntu_bionic_amd64/)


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
| [`persistent_topics`](apt://ros-melodic-persistent-topics): _Persists the contents of specific latched topics between roscore invocations_ | Marc Hanheide | Benjamin Pelletier | MIT |
---

# realsense_ros
Source Code: https://github.com/LCAS/realsense.git (branch: `development`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__realsense_ros__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__realsense_ros__ubuntu_bionic_amd64/)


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
| [`ddynamic_reconfigure`](apt://ros-melodic-ddynamic-reconfigure): _The ddynamic_reconfigure package_ | Raymond Kirk | Noam Dori | BSD |
| [`realsense2_camera`](apt://ros-melodic-realsense2-camera): _RealSense Camera package allowing access to Intel 3D D400 cameras_ | Raymond Kirk | Sergey Dorodnicov, Doron Hirshberg | Apache 2.0 |
---

# robot_pose_publisher
Source Code: None (branch: `master`)


__`rosinstall` definition:__

```
- git:
    local-name: robot_pose_publisher
    uri: None
    version: master
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`robot_pose_publisher`](apt://ros-melodic-robot-pose-publisher): _A Simple Node to Publish the Robot's Position Relative to the Map using TFs_ | Russell Toris | Russell Toris | BSD |
---

# rosduct
Source Code: https://github.com/LCAS/rosduct.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__rosduct__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__rosduct__ubuntu_bionic_amd64/)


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
| [`rosduct`](apt://ros-melodic-rosduct): _ROSduct, the duct of ROS messages. ROSduct acts as a proxy to expose ROS topics, services and parameters from a remote roscore into a local roscore via the [rosbridge protocol](https://github.com/RobotWebTools/rosbridge_suite/blob/develop/ROSBRIDGE_PROTOCOL.md)._ | Marc Hanheide | Sammy Pfeiffer | BSD |
---

# sandbox
Source Code: https://github.com/LCAS/sandbox.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sandbox__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sandbox__ubuntu_bionic_amd64/)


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
| [`catkin_test_pkg`](apt://ros-melodic-catkin-test-pkg): _The catkin_test_pkg package_ | marc |  | TODO |
---

# scitos_common
Source Code: https://github.com/strands-project/scitos_common.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__scitos_common__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__scitos_common__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: scitos_common
    uri: https://github.com/strands-project/scitos_common.git
    version: indigo-devel
```

__depends on the following repositories:__

[`robot_pose_publisher`](#robot_pose_publisher)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`scitos_common`](apt://ros-melodic-scitos-common): _This package contains robot-specific definitions of the SCITOS robot such as the URDF description of the robot's kinematics and dynamics and 3D models of robot components._ | Lars Kunze | Lars Kunze, Nils Bore | BSD |
| [`scitos_description`](apt://ros-melodic-scitos-description): _The scitos_description package contains the description (mechanical, kinematic, visual, etc.) of the SCITOS robot._ | Lars Kunze | Lars Kunze, Nils Bore | BSD |
| [`scitos_msgs`](apt://ros-melodic-scitos-msgs): _Messages for the Scitos-G5 using the MIRA framework._ | cburbridge | cburbridge, Tom Krajnik | MIT |
---

# sentor
Source Code: https://github.com/LCAS/sentor.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sentor__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sentor__ubuntu_bionic_amd64/)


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
| [`sentor`](apt://ros-melodic-sentor): _The sentor package, to check that sensor messages get published_ | Francesco Del Duchetto, Marc Hanheide | Francesco Del Duchetto | MIT |
---

# sicks300
Source Code: https://github.com/strands-project/sicks300.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sicks300__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__sicks300__ubuntu_bionic_amd64/)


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
| [`sicks300`](apt://ros-melodic-sicks300): _Driver for the SICK S300 Professional laser scanner. ROS package for reading continuous data output of the SICK S300 Professional laser scanner via RS-422. Note that it supports both the old (v.1.02) and the new (v.1.03) protocol. Please note that this is an extension of the original "fuerte" driver that was developed by the Autonomous Intelligent Systems Department at Bonn University._ | Marc Hanheide | Dimitri Bohlender | GPL |
---

# slackeros
Source Code: https://github.com/marc-hanheide/slackeros.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__slackeros__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__slackeros__ubuntu_bionic_amd64/)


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
| `slackeros`: _The slackeros package_ | Marc Hanheide |  | MIT |
---

# snap_cart
Source Code: https://github.com/LCAS/snap_cart.git (branch: `melodic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__snap_cart__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__snap_cart__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: snap_cart
    uri: https://github.com/LCAS/snap_cart.git
    version: melodic-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `kobuki_description`: _Description of the Kobuki model.
      Provides the model description of Kobuki for simulation and visualisation. The files in this 
      package are parsed and used by a variety of other components. Most users will not interact directly
      with this package.
      
      WARNING: This package is disabled because it cannot be catkinized by now, as xacro dependency is not
      catkin still. In the interim we use a unary pre-catkin stack named kobuki_description._ | Marc Hanheide | Daniel Stonier, Marcus Liebhardt, Younghun Ju | BSD |
| `obstacle_avoidance`: _The obstacle_avoidance package_ | Marc Hanheide |  | TODO |
| `kobuki_gazebo_plugins`: _Kobuki-specific ROS plugins for Gazebo_ | Marc Hanheide | Marcus Liebhardt | BSD |
| `whycon_loc`: _The whycon_loc package_ | Marc Hanheide | Marc Hanheide | TODO |
| `mqtt_bridge`: _The mqtt_bridge package_ | Marc Hanheide | Junya Hayashi | MIT |
| `usb_cam`: _A ROS Driver for V4L USB Cameras_ | Marc Hanheide, Marc Hanheide | Benjamin Pitzer | BSD |
| `cart_ros_driver`: _The cart_ros_driver package_ | Marc Hanheide |  | TODO |
| `snap_teleop`: _The snap_teleop package_ | Marc Hanheide |  | TODO |
| `kobuki_dashboard`: _The Kobuki dashboard is a RQT-based plug-in for visualising data from Kobuki and giving easy access
    to basic functionalities._ | Marc Hanheide | Ze'ev Klapow, Marcus Liebhardt | BSD |
| `obstacle_detection`: _The obstacle_detection package_ | Marc Hanheide |  | TODO |
| `snap_simulation`: _The snap_simulation package_ | Marc Hanheide |  | TODO |
| `p2os_urdf`: _URDF file descriptions for P2OS/ARCOS robot_ | Marc Hanheide | Hunter L. Allen, David Feil-Seifer, Brian Gerkey, Kasper Stoy, Richard Vaughan, Andrew Howard, Tucker Hermans, ActivMedia Robotics LLC, MobileRobots Inc. | BSD |
| `kobuki_rviz_launchers`: _The kobuki_rviz_launchers package_ | Marc Hanheide | Marcus Liebhardt | BSD |
| `kobuki_desktop`: _Visualisation and simulation tools for Kobuki_ | Marc Hanheide | Marcus Liebhardt | BSD |
| `kobuki_gazebo`: _Kobuki simulation for Gazebo_ | Marc Hanheide | Marcus Liebhardt | BSD |
---

# spencer_people_tracking
Source Code: https://github.com/LCAS/spencer_people_tracking.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__spencer_people_tracking__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__spencer_people_tracking__ubuntu_bionic_amd64/)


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
| `spencer_perception_mocks`: _Perception Mock components for SPENCER_ | Dr. Mock |  | BSD |
| `spencer_control_msgs`: _Messages used for controlling the SPENCER robot platform._ | Timm Linder | Timm Linder | BSD |
| `spencer_tracking_utils`: _Utilities for filtering spencer_tracking_msgs/TrackedPersons output of a person tracker_ | Timm Linder |  | BSD |
| `srl_tracking_exporter`: _Various exporters e.g. for SVG renderings_ | Timm Linder | Timm Linder | BSD |
| `spencer_people_tracking_full`: _A metapackage which depends on all subpackages of the SPENCER People Tracking Framework._ | Timm Linder |  | BSD |
| `pcl_people_detector`: _ROS wrapper for the ground-based people detector from the PCL library, based upon the implementation provided by M. Munaro, F. Basso and E. Menegatti. &quot;Tracking people within groups with RGB-D data&quot;. In Proceedings of the International Conference on Intelligent Robots and Systems (IROS) 2012, Vilamoura (Portugal), 2012._ | Timm Linder | Matteo Munaro, Timm Linder, Timm Linder | BSD |
| `spencer_leg_detector_wrapper`: _Wrapper that integrates the leg_detector from wg-perception into the SPENCER people tracking framework.
    The leg_detector needs to be installed separately from https://github.com/wg-perception/people._ | Timm Linder | Timm Linder | BSD |
| `srl_tracking_logfile_import`: _Imports old CARMEN logfiles containing laser scans and annotations, and allows
     to publish them as ROS topics_ | Timm Linder | Timm Linder | BSD |
| `spencer_group_tracking`: _SPENCER components for tracking groups of persons_ | Timm Linder | Timm Linder | BSD |
| `spencer_tracking_msgs`: _Messages used for Person Detection and Tracking_ | Timm Linder, Stefan Breuers, Lucas Beyer | Timm Linder, Stefan Breuers, Lucas Beyer | BSD |
| `spencer_detected_person_conversion`: _Converter scripts for converting geometry_msgs/PoseArray or people_msgs/PositionMeasurementArray
    to spencer_tracking_msgs/DetectedPersons, and vice versa._ | Timm Linder |  | BSD |
| `spencer_people_tracking_launch`: _Launch files for multi-modal people tracking on the SPENCER robot platform_ | Timm Linder | Timm Linder, Stefan Breuers | BSD |
| `rwth_ground_hog`: _The ground_hog package_ | Christian Dondrup | Christian Dondrup, Dennis Mitzel | GPLv3 |
| `srl_nearest_neighbor_tracker`: _Nearest-neighbor person tracker_ | Timm Linder | Timm Linder, Fabian Girrbach | BSD |
| `spencer_bagfile_tools`: _spencer_bagfile_tools_ | Timm Linder |  | BSD |
| `spencer_social_relation_msgs`: _Messages used for Social Activity Detection and Social Relation Analysis_ | Timm Linder | Timm Linder | BSD |
| `spencer_tracking_rviz_plugin`: _RViz plugin for visualizing tracked and detected persons and groups_ | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) |
| `rwth_ground_plane`: _The rwth_ground_plane package_ | Dennis Mitzel, Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD |
| `spencer_tracking_metrics`: _Wrappers for CLEAR MOT and OSPA (multi-object tracking) metrics which use the SPENCER message definitions_ | Timm Linder | Timm Linder, Fabian Girrbach, Other authors (for actual CLEAR MOT and OSPA implementations) | For research use only (PyMot licensing is unclear) |
| `spencer_social_relations`: _Calculates various kinds of spencer_social_relation_msgs/SocialRelations from spencer_tracking_msgs/TrackedPersons_ | Timm Linder |  | BSD |
| `srl_laser_segmentation`: _Messages and algorithms + ROS nodes for segmentation and annotation of laserscans_ | Timm Linder | Matthias Luber, Timm Linder | BSD |
| `video_to_bagfile`: _Converts video files (e.g. *.mov, *.avi) into ROS bagfiles._ | Timm Linder |  | BSD |
| `spencer_diagnostics`: _Easy-to-use diagnostic tools (e.g. MonitoredPublisher) that publish diagnostic_msgs/DiagnosticArray messages which can be processed
    by diagnostic_aggregator and displayed by rqt_runtime_monitor or rqt_robot_monitor._ | Timm Linder | Timm Linder | BSD |
| `srl_laser_detectors`: _Person detectors for laser range data_ | Timm Linder | Matthias Luber, Kai O. Arras, Timm Linder | BSD |
| `srl_laser_features`: _Features that can be calculated on segments of laser range data, based upon the features described in Matthias Luber's PhD thesis_ | Timm Linder | Kai O. Arras, Matthias Luber, Timm Linder | BSD |
| `track_annotation_tool`: _Standalone tool and supplementary RViz plugin for annotating person tracks_ | Timm Linder | Timm Linder | BSD; CC BY 3.0 (Fugue Icons by Yusuke Kamiyamane) |
| `spencer_vision_msgs`: _Messages used for Vision-related tasks in SPENCER_ | Lucas Beyer, Stefan Breuers, Timm Linder | Timm Linder, Stefan Breuers, Lucas Beyer | BSD |
| `spencer_human_attribute_msgs`: _Messages used for Human Attribute Recognition_ | Timm Linder | Timm Linder | BSD |
| `rwth_perception_people_msgs`: _The rwth_perception_people_msgs package_ | Christian Dondrup | Christian Dondrup, Dennis Mitzel | BSD |
| `spencer_detected_person_association`: _Provides C++ nodelets for fusing spencer_tracking_msgs/DetectedPersons messages output
    by different detectors, associating detected persons with tracked persons, and associating persons detected by a
    single detector with fused detections in the form of spencer_tracking_msgs/CompositeDetectedPersons messages._ | Timm Linder |  | BSD |
| `rwth_upper_body_detector`: _The upper_body_detector package_ | Stefan Breuers | Christian Dondrup, Dennis Mitzel | Academic/research use only |
---

# steering_functions
Source Code: https://github.com/iliad-project/steering_functions.git (branch: `iliad`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__steering_functions__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__steering_functions__ubuntu_bionic_amd64/)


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
| [`steering_functions`](apt://ros-melodic-steering-functions): _The steering_functions package_ | Marc Hanheide | Holger Banzhaf | Apache-2.0 |
---

# strands_webtools
Source Code: https://github.com/strands-project/strands_webtools.git (branch: `kinetic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__strands_webtools__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__strands_webtools__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: strands_webtools
    uri: https://github.com/strands-project/strands_webtools.git
    version: kinetic-devel
```

__depends on the following repositories:__

[`scitos_common`](#scitos_common)
, [`robot_pose_publisher`](#robot_pose_publisher)



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| `strands_webtools`: _Remote control our robots via a browser_ | Lars Kunze | Lars Kunze, Nick Hawes, Marc Hanheide | BSD |
---

# thorvald
Source Code: https://github.com/LCAS/Thorvald.git (branch: `melodic-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__thorvald__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__thorvald__ubuntu_bionic_amd64/)


__`rosinstall` definition:__

```
- git:
    local-name: thorvald
    uri: https://github.com/LCAS/Thorvald.git
    version: melodic-devel
```



__included packages:__

| package | maintainer | authors | licence |
| ------- | ---------- | ------- | ------- |
| [`thorvald_msgs`](apt://ros-melodic-thorvald-msgs): _The thorvald_msgs package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_base`](apt://ros-melodic-thorvald-base): _This package handles communication between ros and the robot's CANopen network. CAN communication is by means of a PCAN-USB adapter and the excellent cob_generic_can package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_teleop`](apt://ros-melodic-thorvald-teleop): _This package converts joy messages into velocity commands for the Thorvald robotic platform_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_gui`](apt://ros-melodic-thorvald-gui): _GUIs for the Thorvald II robot_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_description`](apt://ros-melodic-thorvald-description): _A package for generating Thorvald II model descriptions_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald`](apt://ros-melodic-thorvald): _Metapackage for Thorvald II software_ | Lars Grimstad |  | TODO |
| [`thorvald_twist_mux`](apt://ros-melodic-thorvald-twist-mux): _The thorvald_twist_mux package_ | Lars Grimstad |  | TODO |
| [`thorvald_can_devices`](apt://ros-melodic-thorvald-can-devices): _This package provide an interface for motor drives (and soon also one for batteries) connected to a CAN network._ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_example_robots`](apt://ros-melodic-thorvald-example-robots): _Launch files for bringing up Thorvald II robots_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_bringup`](apt://ros-melodic-thorvald-bringup): _Launch files for bringing up Thorvald II robots_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_gazebo_plugins`](apt://ros-melodic-thorvald-gazebo-plugins): _The thorvald_gazebo_plugins package_ | Lars Grimstad | Lars Grimstad | Proprietary |
| [`thorvald_simulator`](apt://ros-melodic-thorvald-simulator): _Metapackage for Thorvald II simulation software_ | Lars Grimstad |  | TODO |
| [`thorvald_2dnav`](apt://ros-melodic-thorvald-2dnav): _The thorvald_2dnav package_ | Lars Grimstad | Lars Grimstad | Proprietary |
---

# twitter_bootstrap
Source Code: https://github.com/strands-project/twitter_bootstrap.git (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__twitter_bootstrap__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__twitter_bootstrap__ubuntu_bionic_amd64/)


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
| `twitter_bootstrap`: _This package contains the source for Bootstrap and exposes it to catkin in a way that makes it useable within ROS nodes which create webpages. All code under bootstrap is licensed and authored according to the original documentation of that package._ | Nick Hawes |  | MIT |
---

# um7
Source Code: https://github.com/LCAS/um7.git (branch: `indigo-devel`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__um7__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__um7__ubuntu_bionic_amd64/)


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
| `um7`: _The um7 package provides a C++ implementation of the CH Robotics serial protocol, and a
    corresponding ROS node for publishing standard ROS orientation topics from a UM7._ | Daniel Miller, Tony Baltovski | Mike Purvis, Alex Brown | BSD |
---

# velodyne_oru
Source Code: https://github.com/dan11003/velodyne_pointcloud_oru (branch: `master`) [![buildStatus](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__velodyne_oru__ubuntu_bionic_amd64//badge/icon)](https://lcas.lincoln.ac.uk/buildfarm/job/Mdev__velodyne_oru__ubuntu_bionic_amd64/)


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
| [`velodyne_pointcloud_oru`](apt://ros-melodic-velodyne-pointcloud-oru): _Copy of velodyne_pointcloud - Point cloud conversions for Velodyne 3D LIDARs._ | Daniel Adolfsson |  | BSD |

