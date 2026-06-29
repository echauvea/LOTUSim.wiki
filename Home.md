![Home Image](./images/home-img.png)

**LOTUSim** is a opensource multi-agent simulator built by Naval Group to enhance marine research, development and cooperation. The simulation aims to be a openseas simulator, capable of handling aerial, surface and underwater domain. Currently, this is an alpha release of the simulator with more features being released periodically.

The core philosophy of LOTUSim is modularity and distributed system — allowing users to customize nearly every component of the simulation environment and for computing load to be spread out across computers.

This modularity and distributed system is made possible through different communication protocols (such as ROS2 DDS, WebSocket, etc.). The project is inspired by some previous works [Plankton](https://github.com/Liquid-ai/Plankton), [UUV Sim](https://github.com/uuvsimulator/uuv_simulator), [Xdyn](https://github.com/sirehna/xdyn) and is running on Gazebo and ROS 2.

To start using LOTUSim, follow the [Getting Started](getting-started) guide to install all necessary software. For detailed customization, refer to the Developer Guide.

## Video
A demonstrative video of LOTUSim is available on YouTube:

[![LOTUSim Video - IROS2026](https://img.youtube.com/vi/iXDz8ZqSpq4/0.jpg)](https://www.youtube.com/watch?v=iXDz8ZqSpq4)

## Development Team

This project is a joint collaboration between Naval Group Far East and IRL CROSSING, is still under development and will be updated regularly on release. 

For any enquiry, you can contact [our support](mailto:lotusim_support@naval-group.com) : lotusim_support@naval-group.com

### Full-time staff:

#### Naval Group Far East

| Name | Role |  Since |
|------|------|-------|
| [Malcom Neo](https://github.com/malcom-neo) | Tech Lead | 2022 |
| [Julien Prodhon](https://github.com/julienprodhon) | Software Engineer | 2023 |

#### IRL CROSSING

| Name | Since |
|------|-------|
| [Cédric Buche](https://github.com/cedricbuche) | 2023 |
| [Juliette Grosset](https://github.com/grossetjuliette) | 2024 |
| [Marie Dubromel](https://github.com/mariedubro) | 2025 |

### Previous members:

| Name | Role | Years Active |
|------|------|--------------|
| Hélène Lechêne | Software Engineer | 2023-2025 |
| Quentin Arzel | Software Engineer | 2023-2025 |
| Jacob Borthwick-Pellissier | Software Intern | 2025 |
| Benjamin Deneufve | Software Intern | 2025 |
| Tanguy Theulier | Software Engineer | 2024 |
| Raphael Clément | Software Engineer | 2024 |
| Kérian Fiter | Software Intern | 2024 |
| Pierig Havez-Bodivit | Software Intern | 2024 |


## Relevant Publications

If you use [LOTUSim](https://github.com/naval-group/LOTUSim) in your research, or any of the repositories directly linked to LOTUSim
- [LOTUSim-Xdyn](https://github.com/naval-group/LOTUSim-Xdyn),
- [LOTUSim-generic-scenario](https://github.com/naval-group/LOTUSim-generic-scenario),
- [LOTUSim-Unity-modules](https://github.com/naval-group/LOTUSim-Unity-modules),
- [LOTUSim-UI-frontend](https://github.com/naval-group/LOTUSim-UI-frontend),
- [LOTUSim-UI-frontend](https://github.com/naval-group/LOTUSim-UI-backend),

Please cite:

```bibtex
@inproceedings{LOTUSim26iros,
  title     = {{LOTUSim}: Multi-Domain Simulator for Marine Robotics},
  author    = {Buche, Cedric and Grosset, Juliette and Lechene, Helene and Dubromel, Marie and Havez-Bodivit, Pierig and Neo, Malcom and Prodhon, Julien},
  booktitle = {2026 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2026},
  publisher = {IEEE}
}
```