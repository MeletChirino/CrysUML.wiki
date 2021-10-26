# How to use CrysUML

Since this is a code base application that follows a [method](Method) There are plenty of fixed using, basically we will be able to change parameters to have a fixed output that help us planning our project.

# Client Needs

Client needs will be stored as a list instances having every single element, at least, a name(a unique one), a verbose name(name but written nicely) and a description. Optional arguments are `color` and links to another need. This will all be stored in `exigences.py` in root folder.

```python
exigences_list = [
    exigence(
        name = "my_need",
        verbose_name = "My Need",
        description = "This is an exemple of what you can write as description",
        color = "#red",
    ),
        exigence(
        name = "second_need",
        verbose_name = "A Second Need",
        description = "This is an exemple of what you can write as description",
        links = [
            link(exigence="my_need")
        ]
    ),
        exigence(
        name = "third_need",
        verbose_name = "A Third Need",
        description = "This is an exemple of what you can write as description",
        links = [
            link(exigence="my_need"),
            link(exigence="second_need"),
        ]
    ),
]
```

# Use Case Diagram

For a Use Case diagrams we will need actors and cases. We will create actors in `actors.py`

```python
camera = Actor(
        name='camera',
        verbose_name = 'Camera 3D',
        description = 'This group is going to send us speed, position and acceleration because they have an accelerometer',
        type = 'component',
        )
motors = Actor(
        name='motors',
        verbose_name = 'Asservissement de moteurs',
        description = 'We are going to send to this group manual using info',
        type = 'component',
        )

```

Use case have a particular way to work. First of all we must create the cases in `cases.py` like this

```python
single_move = Case(
        name = "Manual mode",
        description = "In this mode we are going to drive the robot with manual buttons to place it where we want.",
        links = [
            link(actor=operator, type='simple'),
            link(actor=motors, type='simple'),
            link(exigence='manual_mode'),
            ]
        )
auto_move = Case(
        name = "Semi-Autonomous Mode",
        links = [
            link(exigence='functions'),
            link(actor=camera, type='simple'),
            link(actor=operator, type='simple'),
            ]
        )

```

Finally you can create your use case diagram in `usecase.py` 

```python
use_case_diagram = Diagram(
        system_name = "Interface Graphique",
        cases = cases_list,
        actors = actors_list
        )
```
If you want to create several use case diagrams you can by just adding new instances of them. If you want to draw them you can write follow lines at the end of the file or in `project.py`

```python
use_case_diagram.create()
```

# Sequence Diagrams

Sequence diagrams are located in `sequences.py`. Every single sequence diagrams is an instance of Sequence class. Here you will find an exemple:

```python
set_parameters = Sequence(
        name = "Set Parameters",
        actors = get_list(Actor),
        links = [
            link(case=set_parameters),
            ],
        sequence_list = [
            activate(actor=operator),
            message(starts=operator, ends=gui, message="set_params(speed, acceleration)", categorie="frontend"),
            activate(actor=gui),
            message(starts=gui, ends=camera, message="speed_default(speed)", categorie="communication"),
            activate(actor=camera),
            message(starts=camera, ends=camera, message="save_speed(speed)", categorie="robot_functions"),
            reponse(starts=camera, ends=gui, message="save_status(OK)", categorie="communication"),
            message(starts=gui, ends=camera, message="accel_default(acceleration)", categorie="communication"),
            message(starts=camera, ends=camera, message="save_accel(accel)", categorie="robot_functions"),
            reponse(starts=camera, ends=gui, message="save_status(OK)", categorie="communication"),
            deactivate(actor=camera),
            reponse(starts=gui, ends=operator, message="Show('Parameters set')", categorie="frontend"),
            deactivate(actor=gui),
            deactivate(actor=operator),
            ],
        )
```

 If you need new actors for the sequence diagrams you can add them below like this.
 
 ```python
 gui = Actor(
        name = 'GUI',
        type = "component"
        )
 ```

 # Specifications

 Specifications is a list of dictionaries like the exigences but written in . Here an exemple:

 ```python
 specs_list = [
        spec(
            name = "piloter",
            verbose_name = "Piloter le robot",
            description = "L'interface doit piloter\nle robot a distance avec\nun ordinateur.",
            links = [
                link(exigence="piloter"),
                ],
            ),
        spec(
            name = "frontend",
            verbose_name = "Frontend",
            description = "L'interface doit avoir un\nfrontend facile a comprendre\npour l'utilisateur en utilisant Qt",
            links = [
                link(spec="piloter", type="extension"),
                link(exigence='interface_graphique'),
                link(exigence='code_language'),
                ],
            ),
        spec(
            name = "api",
            verbose_name = "Communication API",
            description="L'interface doit avoir une\nAPI de communication pour\nechanger des donnes ave\nle robot",
            links = [
                link(spec="piloter", type="extension"),
                link(exigence='wireless'),
                link(exigence="receive_info"),
                ],
            ),
        spec(
            name = "lidar_api",
            verbose_name = "LiDar Data",
            description = "L'API doit recevoir des\ndonnes du LiDar",
            links = [
                link(spec="api", type="extension"),
                link(exigence="receive_info"),
                ]
            ),
        spec(
            name='lidar_process',
            color = '#red',
            verbose_name = 'Lidar Processing',
            description = "Lo'interface doit entre capable\nde processer et manipuler\nl'information du Lidar en\nmoins de 20 seconds",
            links = [
                link(exigence="functions"),
                ]
            ),
        spec(
            name = "lidar_show",
            verbose_name = "Show Lidar",
            description = "Le frontend doit montrer \nl'information du lidar\nde facon comprensible\npour un etre humain",
            links = [
                link(spec='frontend', type="extension"),
                link(spec='lidar_process', type="extension"),
                link(exigence="receive_info"),
                ]
            ),
        spec(
            name = 'data_api',
            verbose_name = 'Get Plain Data',
            description = "L'interface doit recevoir et\nmontrer des donnees\nen text plain comme\nla vitesse ou l'acceleration",
            links = [
                link(spec="frontend", type="extension"),
                link(spec="api", type="extension"),
                link(exigence="receive_info"),
                ]
            ),
        spec(
            name = "buttons",
            verbose_name = "Direction Buttons",
            description = "L'interface doit avoir des\nboutons pour une pilotage\nmanual du robot.\nLes fonctions de ses boutons\nseront :\nAvancer\nReculer\nTourner gauche\nTourner a droite",
            links = [
                link(spec="frontend", type="extension"),
                link(spec="api", type="extension"),
                link(exigence="manual_mode"),
                ],
            ),
        spec(
            name = 'errors',
            verbose_name = 'Error Handling',
            description = "L'interface doit etre capable\nde recevoir les erreurs\ndu robot et de les montrer a\nl'utlisateur",
            links = [
                link(spec="frontend", type="extension"),
                link(spec="api", type="extension"),
                link(exigence="functions"),
                ],
            ),
        spec(
            name = 'select_points',
            verbose_name = 'Points in the map',
            description = 'L\'interface doit etre capable\nde selectioner un point dans\nla representation des donnees\ndu lidar et de le convertir\nen une coordonee relative.',
            links = [
                link(spec='lidar_process', type="extension"),
                link(spec='frontend', type="extension"),
                ],
            ),
        spec(
            name = 'send_coordinates',
            verbose_name = 'Send Coordinates',
            description = "L'api de communication\ndoit etre capable\nd'envoyer des coordonnes\nrelatives de deplacement\npour le movement semi-\nautomatique du robot",
            links = [
                link(spec="api", type="extension"),
                ],
            ),
        spec(
            name = "traject_status",
            verbose_name = 'Traject status',
            description = "L'interface doit nous dire le\nstatus du trajet en mode\nsemiautomatique. Les status\ndisponibles seront :\nMoving\nFinished\nError (si le cas)",
            links = [
                link(spec='api', type="extension"),
                link(spec='frontend', type="extension"),
                link(spec='errors', type="extension"),
                ]
            ),
        spec(
            name = 'set_params',
            verbose_name = "Set Parameters",
            description="L'interface doit etre capable\nde modifier des parametres\nde mouvement du robot comme\nla vitesse ou l'acceleration.",
            links = [
                link(spec='api', type="extension"),
                link(spec='frontend', type="extension"),
                link(spec='data_api', type="extension"),
                link(exigence='settings'),
                ],
            ),
        spec(
            name = 'documentation',
            verbose_name = "Documentation",
            description = "L'interface doit etre\ndocumente en format\nd'oxygen.",
            links = [
                link(spec='rules', type="extension"),
                link(exigence='coding_constraint'),
                ],
            ),
        spec(
            name = 'version_control',
            verbose_name = "Version Control",
            description = "Ils seront utilises git\net github comme\noutils de versionage.",
            links = [
                link(spec='rules', type="extension"),
                link(exigence='version_control'),
                ],
            ),
        spec(
            name = 'languange',
            verbose_name = "Language",
            description = "L'interface sera\ndevelopee en python.",
            links = [
                link(spec='rules', type="extension"),
                link(exigence='code_language'),
                ],
            ),
        spec(
            name = 'rules',
            verbose_name = "Coding rules",
            description = "Le code doit etre\nlisible et suivre des\nregles de developpe-\nment et versionage",
            links = [
                link(exigence='code_language'),
                link(exigence='version_control'),
                link(exigence='coding_constraint'),
                ],
            ),
        ]

 ```

 # Logical architecture

 The logical architecture is created automatically when you add a categorie to message sent in sequence diagrams.
 
 # Physical Architecture

 This one is called physical architecture because of hardware projects but actually here we are going to place all components and ports and their connections. This is gonna help us a lot for knowing how components are going to interact in every logic categorie.

 Here we are going to create `components.py` and create all components with names, description and ports like this

 ```python
 pc_api = Component(
        name = "PC_API",
        description = "API pour etablir la communication entre le robot et l'interface graphique du PC",
        categorie = "communication",
        ports = (
            'socket_tcp',
            'lidar_data_send',
            'params',
            'robot_mecanics',
            'recv_position_data',
            'send_position_data',
            )
        )
robot_api = Component(
        name = 'robot_API',
        verbose_name = "Robot API",
        description = 'Partie de l\'API dedans le robot',
        categorie = 'communication',
        ports = (
            'socket_tcp',
            'bus_4355',
            'recv_position_data',
            'send_position_data',
            )
        )
 ```

 we can add as much components we want. And the end of the file you are going to make a list of connections.
 ```python
 connections_list = [
        connect(# socket --> socket
            port(pc_api,'socket_tcp'),
            port(robot_api, 'socket_tcp'),
            bidirectional = True,
            ),
        connect(# bus inside robot
            port(robot_api,'bus_4355'),
            port(robot, 'bus_4355'),
            bidirectional = True,
            ),
        connect(
            port(ros, 'send_lidar_data'),
            port(Qt_frame, 'lidar_widget'),
            ),
        connect(# ros <-- qt frame
            port(Qt_frame, 'lidar_widget'),
            port(ros, 'recv_position_data'),
            ),
        connect(# api --> ros
            port(pc_api, 'lidar_data_send'),
            port(ros, 'recv_lidar_data'),
            ),
        connect(
            port(Qt_frame, 'params_widget'),
            port(pc_api, 'params'),
            ),
        connect(
            port(pc_api,'robot_mecanics'),
            port(Qt_frame, 'mecanics_widget'),
            ),
        connect(
            port(ros,'send_position_data'),
            port(pc_api, 'recv_position_data'),
            ),
        connect(
            port(pc_api, 'send_position_data'),
            port(robot_api, 'recv_position_data'),
            )

        ]
```

 # Work done so far

 The rest of the method is not developped.