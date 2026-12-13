# Đồ án 3 - Mạng máy tính (25C04)

**Đề tài:** Định tuyến tĩnh, chia mạng con VLSM và phân tích IP/MAC  
**Đơn vị:** Khoa Công nghệ Thông tin, Trường Đại học Khoa học Tự nhiên, ĐHQG-HCM (FIT@HCMUS)  
**Học kỳ:** HK1 (2026-2027) · **GVHD:** ThS. Chung Thùy Linh

Bài đồ án thiết kế sơ đồ mạng trên **Cisco Packet Tracer**, chia mạng con VLSM từ khối `192.168.13.0/24` (Nhóm 13), cấu hình định tuyến tĩnh, cấp phát IP động qua DHCP Relay (`ip helper-address`), cấu hình DNS (`www.nhom13.lab`) và Web server, đồng thời phân tích biến đổi IP, MAC và TTL qua từng chặng.

---

## Thành viên & Phân công

| Thành viên | MSSV | Phần phụ trách | Đóng góp |
| :--- | :---: | :--- | :---: |
| **Nguyễn Đoàn Công Hiếu** | `25127330` | Phần 1: Tính VLSM, dựng sơ đồ `Config/Lab.pkt` (gắn `NM-1FE-TX`), tổng hợp báo cáo | 33.33% |
| **Đỗ Nhật Minh** | `21127355` | Phần 2: Cấu hình IP, Static Routing, DHCP Relay/Pools, DNS, Web, xuất `R1.txt`-`R3.txt`, câu hỏi Phần 2 | 33.34% |
| **Nguyễn Anh Quang Tiến** | `25127518` | Phần 3: Chạy Simulation ARP/ICMP (3 kịch bản), bảng Hop IP/MAC/TTL, câu hỏi & kết luận Phần 3 | 33.33% |

---

## Quy hoạch địa chỉ VLSM (`192.168.13.0/24`)

Giá trị `XX` được tính từ tổng chữ số cuối MSSV của ba thành viên: `0 + 8 + 5 = 13` $\rightarrow$ khối địa chỉ `192.168.13.0/24`.

| Mạng con | Số host | Prefix / Mask | Địa chỉ mạng | Dải khả dụng | Broadcast | Gateway / Ghi chú |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **Sales** (`R1 Fa0/0`) | 100 | `/25` (`255.255.255.128`) | `192.168.13.0` | `.1` - `.126` | `.127` | Gateway `.1` |
| **Marketing** (`R3 Fa0/0`) | 50 | `/26` (`255.255.255.192`) | `192.168.13.128` | `.129` - `.190` | `.191` | Gateway `.129` |
| **IT** (`R1 Fa1/0`) | 25 | `/27` (`255.255.255.224`) | `192.168.13.192` | `.193` - `.222` | `.223` | Gateway `.193` |
| **HR** (`R3 Fa1/0`) | 12 | `/28` (`255.255.255.240`) | `192.168.13.224` | `.225` - `.238` | `.239` | Gateway `.225` |
| **Server** (`R2 Fa1/0`) | 5 | `/29` (`255.255.255.248`) | `192.168.13.240` | `.241` - `.246` | `.247` | Gateway `.241` (`DHCP-DNS`: `.242`, `WEB`: `.243`) |
| **Link R1-R2** (`Fa0/1`-`Fa0/0`) | 2 | `/30` (`255.255.255.252`) | `192.168.13.248` | `.249` - `.250` | `.251` | Point-to-point |
| **Link R2-R3** (`Fa0/1`-`Fa0/1`) | 2 | `/30` (`255.255.255.252`) | `192.168.13.252` | `.253` - `.254` | `.255` | Point-to-point |

---

## Cấu trúc thư mục

```text
├── Config/
│   └── Lab.pkt          # Sơ đồ mạng hoàn chỉnh trên Cisco Packet Tracer (8.2+)
├── R1.txt               # Cấu hình Router R1 (đã gắn module NM-1FE-TX)
├── R2.txt               # Cấu hình Router R2 (đã gắn module NM-1FE-TX)
├── R3.txt               # Cấu hình Router R3 (đã gắn module NM-1FE-TX)
└── README.md