# IT Infrastructure & Networking Lab

## 1. Tổng quan

Dự án thực hành cá nhân nhằm xây dựng và kiểm thử các thành phần cơ bản
của hạ tầng CNTT doanh nghiệp, gồm quản trị máy chủ Windows và mô phỏng
mạng LAN phân VLAN.

Dự án gồm hai phần độc lập:

-   **Windows Server 2019 Lab:** triển khai môi trường domain, quản lý
    người dùng/tài nguyên tập trung, phân quyền thư mục và áp dụng Group
    Policy.
-   **Cisco Packet Tracer Network Lab:** mô phỏng mạng văn phòng hai
    tầng, chia VLAN theo phòng ban và cấu hình định tuyến liên VLAN.

## 2. Công cụ sử dụng

  -----------------------------------------------------------------------
  Công cụ                             Mục đích
  ----------------------------------- -----------------------------------
  VMware Workstation                  Tạo máy ảo để thực hành Windows
                                      Server và Windows Client

  Windows Server 2019                 Domain Controller, AD DS, DNS, File
                                      Sharing và Group Policy

  Windows 10 Client                   Máy trạm tham gia domain và kiểm
                                      thử chính sách

  Cisco Packet Tracer                 Mô phỏng topology, VLAN, trunking,
                                      routing và DHCP
  -----------------------------------------------------------------------

## 3. Windows Server 2019 -- Active Directory & Group Policy

### 3.1. Mục tiêu

Thực hành triển khai môi trường domain nội bộ và quản lý tập trung tài
khoản người dùng, nhóm bảo mật, quyền truy cập thư mục dùng chung và một
số chính sách người dùng.

### 3.2. Mô hình và cấu hình

-   Domain: `ThucHanhNetwork.local`
-   Máy chủ: Windows Server 2019 chạy trên VMware Workstation.
-   Máy trạm: Windows 10 chạy trên VMware Workstation và tham gia
    domain.
-   Các OU: `Phong_KeToan`, `Phong_KinhDoanh`.
-   Tài khoản người dùng: `ketoan01`, `kinhdoanh01`.
-   Security groups: `GG_KeToan`, `GG_KinhDoanh`.

### 3.3. File Server và phân quyền

Cấu trúc thư mục dùng chung:

``` text
C:\DuLieuCongTy
├── KeToan
└── KinhDoanh
```

Phân quyền NTFS theo nhóm:

-   `GG_KeToan`: quyền Modify trên thư mục `KeToan`; quyền Read trên thư
    mục `KinhDoanh`.
-   `GG_KinhDoanh`: quyền Modify trên thư mục `KinhDoanh`; quyền Read
    trên thư mục `KeToan`.

Quyền truy cập thực tế còn phụ thuộc vào sự kết hợp giữa Share
Permissions và NTFS Permissions.

Đường dẫn truy cập có dạng:

``` text
\\<Ten-May-Chu>\DuLieuCongTy\KeToan
\\<Ten-May-Chu>\DuLieuCongTy\KinhDoanh
```

Thay `<Ten-May-Chu>` bằng hostname hiện tại của máy chủ.

### 3.4. Group Policy

Các chính sách đã thực hành gồm:

-   Ánh xạ ổ đĩa mạng theo phòng ban bằng Group Policy Preferences /
    Drive Maps.
-   Áp dụng chính sách người dùng để giới hạn quyền truy cập một số
    thiết lập Windows theo cấu hình đã tạo.

Tên GPO Drive Mapping đã sử dụng:

-   `GPO_KeToan_DriveMapping`
-   `GPO_KinhDoanh_DriveMapping`

Tên GPO hạn chế người dùng có thể khác tùy tên thực tế trong Group
Policy Management.

### 3.5. Kiểm thử

Các nội dung kiểm thử gồm:

-   Máy Windows Client tham gia domain.
-   Đăng nhập bằng tài khoản domain thuộc từng phòng ban.
-   Kiểm tra ổ đĩa mạng được ánh xạ theo người dùng.
-   Kiểm tra quyền đọc/ghi thư mục theo nhóm.
-   Kiểm tra Group Policy được áp dụng trên máy trạm.

## 4. Cisco Packet Tracer -- VLAN & Inter-VLAN Routing

### 4.1. Mục tiêu

Mô phỏng mạng LAN văn phòng hai tầng, phân chia mạng theo phòng ban và
nhóm thiết bị để thực hành cấu hình VLAN, trunking, định tuyến liên VLAN
và cấp phát địa chỉ IP.

### 4.2. Topology

Mô hình gồm:

-   01 Router Cisco 2911.
-   02 Switch.
-   Các PC đại diện cho thiết bị đầu cuối thuộc từng VLAN.

### 4.3. Phân chia VLAN và địa chỉ IP

  ---------------------------------------------------------------------------------
  VLAN           Nhóm thiết bị  Network             Default Gateway  Cấp IP
  -------------- -------------- ------------------- ---------------- --------------
  VLAN 10        Kế toán        `192.168.10.0/24`   `192.168.10.1`   DHCP

  VLAN 20        Kinh doanh     `192.168.20.0/24`   `192.168.20.1`   DHCP

  VLAN 30        Server &       `192.168.30.0/24`   `192.168.30.1`   IP tĩnh
                 Printer                                             
  ---------------------------------------------------------------------------------

Trong mô hình mô phỏng, một PC có địa chỉ `192.168.30.10/24`, gateway
`192.168.30.1`, được sử dụng làm thiết bị đại diện cho VLAN 30. PC này
không được cấu hình làm DNS Server.

### 4.4. Các kỹ thuật thực hành

-   Tạo và gán cổng switch vào VLAN theo nhóm thiết bị.
-   Cấu hình trunk để vận chuyển lưu lượng của các VLAN qua liên kết
    switch.
-   Cấu hình router subinterface với 802.1Q encapsulation để thực hiện
    Inter-VLAN Routing.
-   Cấu hình DHCP pool cho VLAN 10 và VLAN 20.
-   Cấu hình IP tĩnh cho PC đại diện VLAN 30.

### 4.5. Kiểm thử

Các nội dung kiểm thử gồm:

-   Kiểm tra PC VLAN 10 và VLAN 20 nhận địa chỉ từ DHCP.
-   Kiểm tra địa chỉ IP tĩnh của PC VLAN 30.
-   Ping default gateway của từng VLAN.
-   Kiểm tra kết nối giữa các VLAN.
-   Kiểm tra VLAN và trạng thái trunk trên switch.

**Giới hạn kiểm thử:** NAT/PAT chưa được xác nhận hoạt động. Mô hình
chưa có kết quả kiểm thử kết nối tới mạng bên ngoài, do đó không xem
NAT/PAT là chức năng đã nghiệm thu.

## 5. Kết quả và phạm vi

Dự án giúp thực hành các tác vụ nền tảng trong quản trị hệ thống Windows
và cấu hình mạng LAN doanh nghiệp ở môi trường ảo hóa/mô phỏng.

Đây là dự án lab cá nhân phục vụ học tập, không phải hệ thống đang vận
hành trong môi trường doanh nghiệp thực tế.

## 6. Cấu trúc thư mục đề xuất

``` text
Windows_Server_2019_Lab/
├── 01_Documentation/
│   ├── README.md
│   └── Configuration_Guide.docx
├── 02_Screenshots/
├── 03_GPO_Backup/
├── 04_GPO_Reports/
├── 05_Test_Results/
└── 06_Network_Lab/
    ├── Network_Topology.png
    ├── Network_Lab.pkt
    └── Network_Configuration.pdf
```
