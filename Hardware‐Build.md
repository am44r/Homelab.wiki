# Hardware Specifications: Lenovo P920

The backbone of this lab is a **Lenovo ThinkStation P920** chassis. This platform was chosen for its dual-socket scalability, superior thermal management, and robust power supply.

## 💻 Components
| Component | Specification |
| :--- | :--- |
| **Chassis** | Lenovo P920 |
| **CPU** | [2x Intel Xeon Gold 6138] |
| **RAM** | [128GB DDR4 ECC] |
| **Boot Drive** | [128GB Samsung 2.5in SATA SSD] |
| **Storage Pool** | [ 1x 2TB Enterprise SATA HDD, 2x 500GB Samsung Evo 970, 1x 500GB Samsung 2.5in SATA SSD] |
| **Networking** | Dual 10GbE SFP+ (Integrated) |

## 🏗️ Design Decisions
* **Chassis Choice:** The P920 allows for tool-less drive swaps and high-efficiency cooling, essential for 24/7 uptime.
* **ZFS Storage:** Storage is configured using ZFS to provide data integrity and snapshot capabilities.