<p align="center"><img src="banner.svg" alt="NVIDIA NCP-IB Certification Exam Study Guide" width="100%" /></p>

[![NVIDIA Certified](https://img.shields.io/badge/NVIDIA-Certified%20Professional-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](https://www.nvidia.com/en-us/learn/certification/)
[![Track](https://img.shields.io/badge/Track-InfiniBand%20Networking-0F172A?style=for-the-badge)](#section-1-exam-overview--candidate-profile)
[![Level](https://img.shields.io/badge/Level-Professional%20(NCP)-1E293B?style=for-the-badge)](#section-2-key-exam-specifications)
[![Passing Score](https://img.shields.io/badge/Passing%20Score-Verify%20Official%20Guide-334155?style=for-the-badge)](#section-2-key-exam-specifications)
[![Practice Tests](https://img.shields.io/badge/Practice%20Tests-CertsClub%20(club20)-065F46?style=for-the-badge)](https://www.certsclub.com/)

# NVIDIA NCP-IB Exam Preparation Guide

## Section 1: Exam Overview & Candidate Profile
The **NCP-IB** exam validates professional-level skills in InfiniBand fabric architecture, subnet management, RDMA transport, congestion control, security/partitioning, and troubleshooting for HPC and AI clusters. It suits HPC network engineers, storage architects, and fabric operators.

## Section 2: Key Exam Specifications
| Specification | Details |
| :--- | :--- |
| **Exam Code** | `NCP-IB` |
| **Credential Level** | Professional |
| **Duration** | Confirm current sitting window on NVIDIA Certification portal |
| **Question Count** | Confirm current blueprint format on NVIDIA Certification portal |
| **Passing Score** | Scaled score (verify current threshold on official guide) |
| **Format** | Multiple-choice / scenario-based proctored exam |
| **Testing Provider** | Official NVIDIA proctoring partner (online or test center) |

## Section 3: Official Blueprint & Exam Domain Breakdown with Weightings
Verify exact percentage weights against the latest NVIDIA exam guide before scheduling:

1. **InfiniBand Architecture & Topologies** — HCAs, switches, fat-tree/Dragonfly+ designs, and non-blocking fabric planning.
2. **Subnet Management & Routing** — Subnet manager redundancy, LID/GUID addressing, routing engines, and unicast/multicast tables.
3. **RDMA & Transport Mechanics** — Queue pairs, completion queues, credit-based flow control, and reliability modes.
4. **Congestion Control & QoS** — Service levels, virtual lanes, arbitration, and telemetry-driven mitigation.
5. **Partitioning, Security & Diagnostics** — P_Keys, fabric validation, link flap/symbol-error analysis, and failover.

## Section 4: Deep Dive into Complex / Challenging Technical Topics
* **Subnet Manager High Availability:** Configure redundant masters with deterministic priorities and verify split-brain/failover behavior during maintenance.
* **P_Key Partitioning & Isolation:** Separate tenant traffic cleanly so misconfigured endpoints cannot cross administrative or storage boundaries.
* **Signal Integrity & Link Diagnostics:** Track symbol errors, bit-error rates, and flapping ports early to prevent silent collective stalls.

## Section 5: Scenario-Based Demo / Practice Questions
### Question 1
Which mechanism isolates tenant traffic at the InfiniBand fabric layer?

- A. Partition Keys (P_Keys) and subnet policy enforcement
- B. Changing browser user-agent strings
- C. Disabling link CRC checks
- D. Sharing a single unsegmented default GUID map

**Correct Answer:** **A**  
**Explanation:** P_Keys control membership and communication permissions across InfiniBand partitions.

### Question 2
During fabric bring-up, several host ports show degraded link widths. What should you inspect first?

- A. Cabling, transceivers/optics, port seating, and firmware/link-training diagnostics
- B. Application JSON schemas
- C. Git commit history
- D. Local desktop wallpaper settings

**Correct Answer:** **A**  
**Explanation:** Degraded link widths typically trace back to physical layer, optical, or negotiation faults.

## Section 6: Recommended Preparation Strategy & Practice Testing Engine
1. Review InfiniBand routing algorithms, credit-based flow control, and fabric telemetry tools.
2. Practice interpreting port counters and subnet manager failover states.
3. Reinforce exam timing and scenario reading with practice tests from **CertsClub** (`https://www.certsclub.com/oracle/` for catalog reference / CertsClub practice portal) using 20% discount coupon code **`club20`** where applicable.

## Section 7: Official Documentation & References
* [NVIDIA Certification & Training Portal](https://www.nvidia.com/en-us/learn/certification/)
* [NVIDIA Technical Documentation](https://docs.nvidia.com/)
* [NVIDIA Developer Forums](https://forums.developer.nvidia.com/)

## Section 8: SEO & Discovery Keywords
`NCP-IB`, `NVIDIA NCP-IB`, `InfiniBand certification`, `RDMA fabric`, `subnet manager`, `P_Keys`, `HPC networking`, `Nvidia-Exams`
