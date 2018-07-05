# Architecture Constraints

The project is restricted to some constraints listed here

## Technical Constraints
| Constraint | Background |
|---|---|
| Qt Framework | The application should utilize a Qt/QML user interface. First because Qt looks modern and is highly customizable. Second it is intended to further increase know-how on Qt programming |
| C++ | This application is also to delve into the latest C++ language version |
| GNU GPLv3 | third party software used in this project has to be available under GNU GPLv3 or later versions. |
| Mobile friendly | the application should look and behave the same on a mobile device with a screen of at least 6'' (6 inches) as it does on a normal pc screen |
| Interoperability | The programm should be deployable on all common operating systems for desktop pc. That includes Windows, MacOS and Linux. |
| Database Access | The database access should be available worldwide after initial release |

## Organizational Constraints
| Constraint | Background |
|---|---|
| Team | the maintainer of the project can/should utilize pull request from other contributors |
| Time Schedule | The project starts in July 2018 and a desireable target for potential release is October 2018 with few key-features. After that there is no real timeline |
| IDE independent setup | the project should receive a CMakeList setup to enable an independent development process. Everyone should be free to use whatever tool he likes. |
| Testing | Continous integration with unit tests on Travis CI |
| Open Source Publishment | source should be published under GNU GPLv3 or any later versions. Documentation is part of github markdown wiki page. |

## Conventions
| Constraint | Background |
|---|---|
| Architecture documentation | the architecture documentation is written in arc42 standard |
| Planing documentation | the planing is done in Trello and partially documented in markdown direclty in github |
| Language | the entire project (including code, documentation, communication ) is done in english |
| Coding conventions | In general the coding should be in a readable and understandable way. Write only code you can stand up for and which you would like to see from others |
| Naming conventions | see coding conventions. In addition all class are placed under certain userdefined namespaces listed below. |

* namespace for UI: `namespace QtSatUi { namespace Ui { ... } }`
* namespace for UI-Backend: `namespace QtSatUi { namespace Backend { ... } }`
* namespace for database: `namespace QtSatDatabase { ... }`
* namespace for signal processing: `namespace QtSatSignals { ... }`

