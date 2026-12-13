<div align="center">

# 🌐 Đồ án 3 – Mạng máy tính (25C04)

**Định tuyến tĩnh, chia mạng con VLSM và phân tích IP/MAC**

[![Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)]()
[![Subnetting](https://img.shields.io/badge/Addressing-VLSM%20%2F24-0A66C2?style=for-the-badge)]()
[![Routing](https://img.shields.io/badge/Routing-Static%20Routing-2E7D32?style=for-the-badge)]()
[![Services](https://img.shields.io/badge/Services-DHCP%20%7C%20DNS%20%7C%20HTTP-6A1B9A?style=for-the-badge)]()

*Đồ án môn học **Mạng máy tính (25C04)** · Khoa Công nghệ Thông tin, ĐH Khoa học Tự nhiên, ĐHQG-HCM<br>Học kỳ 1, Năm học 2026–2027 · GVHD: **ThS. Chung Thùy Linh***

</div>

---

## 📖 Giới thiệu

Bài đồ án thiết kế sơ đồ mạng trên **Cisco Packet Tracer**, chia mạng con VLSM từ khối `192.168.13.0/24`, cấu hình định tuyến tĩnh, cấp phát IP động qua DHCP Relay (`ip helper-address`), cấu hình DNS (`www.nhom13.lab`) và Web server, đồng thời phân tích biến đổi IP, MAC và TTL qua từng chặng.

## 👥 Thành viên & Phân công

| Thành viên | MSSV | Phần phụ trách | Đóng góp |
| :--- | :---: | :--- | :---: |
| Nguyễn Đoàn Công Hiếu | `25127330` | Phần 1: Tính VLSM, dựng sơ đồ `Config/Lab.pkt` (gắn `NM-1FE-TX`), tổng hợp báo cáo | 33.33% |
| Đỗ Nhật Minh | `21127355` | Phần 2: Cấu hình IP, Static Routing, DHCP Relay/Pools, DNS, Web, xuất `Config/R1.txt`–`R3.txt`, câu hỏi Phần 2 | 33.34% |
| Nguyễn Anh Quang Tiến | `25127518` | Phần 3: Chạy Simulation ARP/ICMP 3 kịch bản, bảng Hop IP/MAC/TTL, câu hỏi & kết luận Phần 3 | 33.33% |

## 🗺️ Quy hoạch địa chỉ VLSM (`192.168.13.0/24`)

Tổng chữ số cuối MSSV: `0 + 8 + 5 = 13` → khối `192.168.13.0/24`.

| Mạng con | Hosts | Prefix / Mask | Network | Dải khả dụng | Broadcast | Gateway / Ghi chú |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| Sales (`R1 Fa0/0`) | 100 | `/25` (`255.255.255.128`) | `192.168.13.0` | `.1` – `.126` | `.127` | Gateway `.1` |
| Marketing (`R3 Fa0/0`) | 50 | `/26` (`255.255.255.192`) | `192.168.13.128` | `.129` – `.190` | `.191` | Gateway `.129` |
| IT (`R1 Fa1/0`) | 25 | `/27` (`255.255.255.224`) | `192.168.13.192` | `.193` – `.222` | `.223` | Gateway `.193` |
| HR (`R3 Fa1/0`) | 12 | `/28` (`255.255.255.240`) | `192.168.13.224` | `.225` – `.238` | `.239` | Gateway `.225` |
| Server (`R2 Fa1/0`) | 5 | `/29` (`255.255.255.248`) | `192.168.13.240` | `.241` – `.246` | `.247` | Gateway `.241` (`DHCP-DNS`: `.242`, `WEB`: `.243`) |
| Link R1–R2 (`Fa0/1`–`Fa0/0`) | 2 | `/30` (`255.255.255.252`) | `192.168.13.248` | `.249` – `.250` | `.251` | Point-to-point |
| Link R2–R3 (`Fa0/1`–`Fa0/1`) | 2 | `/30` (`255.255.255.252`) | `192.168.13.252` | `.253` – `.254` | `.255` | Point-to-point |

## 📁 Cấu trúc thư mục

```text
├── Config/
│   ├── Lab.pkt          # Sơ đồ mạng hoàn chỉnh trên Cisco Packet Tracer (8.2+)
│   ├── R1.txt           # Cấu hình Router R1 (đã gắn module NM-1FE-TX)
│   ├── R2.txt           # Cấu hình Router R2 (đã gắn module NM-1FE-TX)
│   └── R3.txt           # Cấu hình Router R3 (đã gắn module NM-1FE-TX)
├── README.md
└── Report.pdf           # Báo cáo chi tiết Đồ án 3