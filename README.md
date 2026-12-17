# VXLAN-EVPN-Anycast-Lab
<img width="1140" height="841" alt="image" src="https://github.com/user-attachments/assets/70738018-3d43-4b35-ba25-e1a68d718eec" />

| Thiết bị | IP | Gateway | Cổng nối |
| --- | --- | --- | --- |
| VPC6 (VLAN 10) | 192.168.10.6/24 | 192.168.10.254 | Leaf1 E1/3 |
| VPC7 (VLAN 20) | 192.168.20.7/24 | 192.168.20.254 | Leaf1 E1/4 |
| VPC9 (VLAN 10) | 192.168.10.9/24 | 192.168.10.254 | Leaf2 E1/3 |
| VPC10 (VLAN 20) | 192.168.20.10/24 | 192.168.20.254 | Leaf2 E1/4 |
| VPC Internet | 113.0.12.2/24 | 113.0.12.1 | Router-Bien e0/1 |

## 1. Spine1

```
hostname Spine1                   # Đặt tên thiết bị
feature ospf                      # Bật tính năng OSPF
feature bgp                       # Bật tính năng BGP
nv overlay evpn                   # Bật EVPN control plane, cần để dùng address-family l2vpn evpn

router ospf 1                     # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.1.1.1              # Định danh OSPF, đặt trùng IP loopback0

interface loopback0               # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.1.1.1/32          # IP loopback, mask /32 (một host)
  ip router ospf 1 area 0.0.0.0   # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1             # Cổng nối tới Leaf1
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.1/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

interface Ethernet1/2             # Cổng nối tới Leaf2
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.5/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

interface Ethernet1/3             # Cổng nối tới Border-Leaf
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.9/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

router bgp 65000                  # Chạy BGP AS 65000 (iBGP, cùng AS với các Leaf)
  router-id 10.1.1.1              # Định danh BGP
  neighbor 10.3.3.3               # Peer BGP với Leaf1 (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.4.4.4               # Peer BGP với Leaf2 (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.5.5.5               # Peer BGP với Border-Leaf (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
```

## 2. Spine2

```
hostname Spine2                   # Đặt tên thiết bị
feature ospf                      # Bật tính năng OSPF
feature bgp                       # Bật tính năng BGP
nv overlay evpn                   # Bật EVPN control plane, cần để dùng address-family l2vpn evpn

router ospf 1                     # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.2.2.2              # Định danh OSPF, đặt trùng IP loopback0

interface loopback0               # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.2.2.2/32          # IP loopback, mask /32 (một host)
  ip router ospf 1 area 0.0.0.0   # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1             # Cổng nối tới Leaf1
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.1/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

interface Ethernet1/2             # Cổng nối tới Leaf2
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.5/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

interface Ethernet1/3             # Cổng nối tới Border-Leaf
  no switchport                   # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.9/30          # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0   # Chạy OSPF area 0 trên link này
  no shutdown                     # Bật cổng

router bgp 65000                  # Chạy BGP AS 65000 (iBGP, cùng AS với các Leaf)
  router-id 10.2.2.2              # Định danh BGP
  neighbor 10.3.3.3               # Peer BGP với Leaf1 (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.4.4.4               # Peer BGP với Leaf2 (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.5.5.5               # Peer BGP với Border-Leaf (qua loopback)
    remote-as 65000               # Cùng AS 65000 nên là iBGP
    update-source loopback0       # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
```

## 3. Leaf1

```
hostname Leaf1                                         # Đặt tên thiết bị
# --- Bật tính năng ---
feature ospf                                           # Bật OSPF
feature bgp                                            # Bật BGP
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.3.3.3                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                    # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.3.3.3/32                               # IP loopback, mask /32 (một host)
  ip router ospf 1 area 0.0.0.0                        # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1                                  # Cổng nối tới Spine1
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.2/30                               # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

interface Ethernet1/2                                  # Cổng nối tới Spine2
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.2/30                               # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

# --- VLAN và VNI ---
vlan 10                                                # Tạo VLAN 10
  vn-segment 10010                                     # Ánh xạ VLAN 10 sang L2VNI 10010
vlan 20                                                # Tạo VLAN 20
  vn-segment 10020                                     # Ánh xạ VLAN 20 sang L2VNI 10020
vlan 50                                                # VLAN dành cho L3VNI, không có host
  vn-segment 50000                                     # Ánh xạ VLAN 50 sang L3VNI 50000

# --- Cổng nối VPC ---
interface Ethernet1/3                                  # Cổng nối VPC6
  switchport                                           # Đảm bảo là cổng Layer 2
  switchport mode access                               # Cổng access, host gửi frame không gắn tag
  switchport access vlan 10                            # Đưa host vào VLAN 10
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                          # Bật cổng

interface Ethernet1/4                                  # Cổng nối VPC7
  switchport                                           # Đảm bảo là cổng Layer 2
  switchport mode access                               # Cổng access, host gửi frame không gắn tag
  switchport access vlan 20                            # Đưa host vào VLAN 20
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                          # Bật cổng

# --- VRF Tenant ---
vrf context TENANT-A                                   # Tạo VRF (bảng định tuyến riêng của tenant)
  vni 50000                                            # L3VNI của VRF, phải giống nhau trên mọi VTEP
  rd auto                                              # Tự sinh Route Distinguisher
  address-family ipv4 unicast                          # Cấu hình cho route IPv4 của VRF
    route-target both auto evpn                        # Tự sinh RT 65000:50000, vừa import vừa export qua EVPN

# --- Anycast Gateway ---
fabric forwarding anycast-gateway-mac 0000.2222.3333   # MAC ảo dùng chung cho gateway, giống nhau trên mọi VTEP

interface Vlan10                                       # SVI là gateway của VLAN 10
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan20                                       # SVI là gateway của VLAN 20
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan50                                       # SVI của L3VNI
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                          # Bật SVI

# --- VTEP ---
interface nve1                                         # Interface VTEP, đóng và mở gói VXLAN
  host-reachability protocol bgp                       # Học VTEP và host từ xa qua BGP EVPN
  source-interface loopback0                           # IP nguồn của tunnel là loopback0
  member vni 10010-10020                               # Đưa các L2VNI vào tunnel (chỉ 10010 và 10020 có VLAN thật)
    ingress-replication protocol bgp                   # Gửi BUM bằng cách nhân bản unicast tới các VTEP học qua BGP
  member vni 50000 associate-vrf                       # Khai báo 50000 là L3VNI của VRF
  no shutdown                                          # Bật VTEP, thiếu dòng này thì mọi VNI sẽ Down

# --- BGP EVPN ---
route-map RM-CONNECTED permit 10                       # Route-map không có match, cho phép tất cả (NX-OS bắt buộc có khi redistribute)

router bgp 65000                                       # Chạy BGP AS 65000
  router-id 10.3.3.3                                   # Định danh BGP
  address-family ipv4 unicast                          # Mở ngăn IPv4 global (lab này không dùng đến)
  neighbor 10.1.1.1                                    # Peer BGP với Spine1 (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                    # Peer BGP với Spine2 (dự phòng) (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  vrf TENANT-A                                         # Cấu hình BGP cho VRF
    address-family ipv4 unicast                        # Route IPv4 của VRF
      redistribute direct route-map RM-CONNECTED       # Đưa mạng nối trực tiếp (192.168.x.0/24) vào BGP để quảng bá qua EVPN

evpn                                                   # Cấu hình EVPN cho các L2VNI
  vni 10010 l2                                         # L2VNI của VLAN 10
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10010
    route-target export auto                           # Gắn RT 65000:10010 khi gửi route
  vni 10020 l2                                         # L2VNI của VLAN 20
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10020
    route-target export auto                           # Gắn RT 65000:10020 khi gửi route
```

## 4. Leaf2

```
hostname Leaf2                                         # Đặt tên thiết bị
# --- Bật tính năng ---
feature ospf                                           # Bật OSPF
feature bgp                                            # Bật BGP
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.4.4.4                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                    # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.4.4.4/32                               # IP loopback, mask /32 (một host)
  ip router ospf 1 area 0.0.0.0                        # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1                                  # Cổng nối tới Spine1
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.6/30                               # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

interface Ethernet1/2                                  # Cổng nối tới Spine2
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.6/30                               # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

# --- VLAN và VNI ---
vlan 10                                                # Tạo VLAN 10
  vn-segment 10010                                     # Ánh xạ VLAN 10 sang L2VNI 10010
vlan 20                                                # Tạo VLAN 20
  vn-segment 10020                                     # Ánh xạ VLAN 20 sang L2VNI 10020
vlan 50                                                # VLAN dành cho L3VNI, không có host
  vn-segment 50000                                     # Ánh xạ VLAN 50 sang L3VNI 50000

# --- Cổng nối VPC ---
interface Ethernet1/3                                  # Cổng nối VPC9
  switchport                                           # Đảm bảo là cổng Layer 2
  switchport mode access                               # Cổng access, host gửi frame không gắn tag
  switchport access vlan 10                            # Đưa host vào VLAN 10
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                          # Bật cổng

interface Ethernet1/4                                  # Cổng nối VPC10
  switchport                                           # Đảm bảo là cổng Layer 2
  switchport mode access                               # Cổng access, host gửi frame không gắn tag
  switchport access vlan 20                            # Đưa host vào VLAN 20
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                          # Bật cổng

# --- VRF Tenant ---
vrf context TENANT-A                                   # Tạo VRF (bảng định tuyến riêng của tenant)
  vni 50000                                            # L3VNI của VRF, phải giống nhau trên mọi VTEP
  rd auto                                              # Tự sinh Route Distinguisher
  address-family ipv4 unicast                          # Cấu hình cho route IPv4 của VRF
    route-target both auto evpn                        # Tự sinh RT 65000:50000, vừa import vừa export qua EVPN

# --- Anycast Gateway ---
fabric forwarding anycast-gateway-mac 0000.2222.3333   # MAC ảo dùng chung cho gateway, giống nhau trên mọi VTEP

interface Vlan10                                       # SVI là gateway của VLAN 10
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan20                                       # SVI là gateway của VLAN 20
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan50                                       # SVI của L3VNI
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                          # Bật SVI

# --- VTEP ---
interface nve1                                         # Interface VTEP, đóng và mở gói VXLAN
  host-reachability protocol bgp                       # Học VTEP và host từ xa qua BGP EVPN
  source-interface loopback0                           # IP nguồn của tunnel là loopback0
  member vni 10010-10020                               # Đưa các L2VNI vào tunnel (chỉ 10010 và 10020 có VLAN thật)
    ingress-replication protocol bgp                   # Gửi BUM bằng cách nhân bản unicast tới các VTEP học qua BGP
  member vni 50000 associate-vrf                       # Khai báo 50000 là L3VNI của VRF
  no shutdown                                          # Bật VTEP, thiếu dòng này thì mọi VNI sẽ Down

# --- BGP EVPN ---
route-map RM-CONNECTED permit 10                       # Route-map không có match, cho phép tất cả (NX-OS bắt buộc có khi redistribute)

router bgp 65000                                       # Chạy BGP AS 65000
  router-id 10.4.4.4                                   # Định danh BGP
  address-family ipv4 unicast                          # Mở ngăn IPv4 global (lab này không dùng đến)
  neighbor 10.1.1.1                                    # Peer BGP với Spine1 (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                    # Peer BGP với Spine2 (dự phòng) (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  vrf TENANT-A                                         # Cấu hình BGP cho VRF
    address-family ipv4 unicast                        # Route IPv4 của VRF
      redistribute direct route-map RM-CONNECTED       # Đưa mạng nối trực tiếp (192.168.x.0/24) vào BGP để quảng bá qua EVPN

evpn                                                   # Cấu hình EVPN cho các L2VNI
  vni 10010 l2                                         # L2VNI của VLAN 10
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10010
    route-target export auto                           # Gắn RT 65000:10010 khi gửi route
  vni 10020 l2                                         # L2VNI của VLAN 20
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10020
    route-target export auto                           # Gắn RT 65000:10020 khi gửi route
```

## 5. Border-Leaf

```
hostname Border-Leaf                                   # Đặt tên thiết bị
# --- Bật tính năng ---
feature ospf                                           # Bật OSPF
feature bgp                                            # Bật BGP
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.5.5.5                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                    # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.5.5.5/32                               # IP loopback, mask /32 (một host)
  ip router ospf 1 area 0.0.0.0                        # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1                                  # Cổng nối tới Spine1
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.1.10/30                              # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

interface Ethernet1/2                                  # Cổng nối tới Spine2
  no switchport                                        # Đổi cổng thành Layer 3 (cổng routed)
  ip address 10.0.2.10/30                              # IP link point-to-point, mask /30, hai đầu phải cùng /30
  ip router ospf 1 area 0.0.0.0                        # Chạy OSPF area 0 trên link này
  no shutdown                                          # Bật cổng

# --- VLAN và VNI ---
vlan 10                                                # Tạo VLAN 10
  vn-segment 10010                                     # Ánh xạ VLAN 10 sang L2VNI 10010
vlan 20                                                # Tạo VLAN 20
  vn-segment 10020                                     # Ánh xạ VLAN 20 sang L2VNI 10020
vlan 50                                                # VLAN dành cho L3VNI, không có host
  vn-segment 50000                                     # Ánh xạ VLAN 50 sang L3VNI 50000

# --- VRF Tenant ---
vrf context TENANT-A                                   # Tạo VRF (bảng định tuyến riêng của tenant)
  vni 50000                                            # L3VNI của VRF, phải giống nhau trên mọi VTEP
  rd auto                                              # Tự sinh Route Distinguisher
  address-family ipv4 unicast                          # Cấu hình cho route IPv4 của VRF
    route-target both auto evpn                        # Tự sinh RT 65000:50000, vừa import vừa export qua EVPN

# --- Anycast Gateway ---
fabric forwarding anycast-gateway-mac 0000.2222.3333   # MAC ảo dùng chung cho gateway, giống nhau trên mọi VTEP

interface Vlan10                                       # SVI là gateway của VLAN 10
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan20                                       # SVI là gateway của VLAN 20
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          # Bật SVI

interface Vlan50                                       # SVI của L3VNI
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                          # Bật SVI

# --- VTEP ---
interface nve1                                         # Interface VTEP, đóng và mở gói VXLAN
  host-reachability protocol bgp                       # Học VTEP và host từ xa qua BGP EVPN
  source-interface loopback0                           # IP nguồn của tunnel là loopback0
  member vni 10010-10020                               # Đưa các L2VNI vào tunnel (chỉ 10010 và 10020 có VLAN thật)
    ingress-replication protocol bgp                   # Gửi BUM bằng cách nhân bản unicast tới các VTEP học qua BGP
  member vni 50000 associate-vrf                       # Khai báo 50000 là L3VNI của VRF
  no shutdown                                          # Bật VTEP, thiếu dòng này thì mọi VNI sẽ Down

# --- BGP EVPN ---
route-map RM-CONNECTED permit 10                       # Route-map không có match, cho phép tất cả (NX-OS bắt buộc có khi redistribute)

router bgp 65000                                       # Chạy BGP AS 65000
  router-id 10.5.5.5                                   # Định danh BGP
  address-family ipv4 unicast                          # Mở ngăn IPv4 global (lab này không dùng đến)
  neighbor 10.1.1.1                                    # Peer BGP với Spine1 (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                    # Peer BGP với Spine2 (dự phòng) (qua loopback)
    remote-as 65000                                    # Cùng AS 65000 nên là iBGP
    update-source loopback0                            # Phiên BGP xuất phát từ loopback0, không phụ thuộc link vật lý
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  vrf TENANT-A                                         # Cấu hình BGP cho VRF
    address-family ipv4 unicast                        # Route IPv4 của VRF
      redistribute direct route-map RM-CONNECTED       # Đưa mạng nối trực tiếp (192.168.x.0/24) vào BGP để quảng bá qua EVPN

evpn                                                   # Cấu hình EVPN cho các L2VNI
  vni 10010 l2                                         # L2VNI của VLAN 10
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10010
    route-target export auto                           # Gắn RT 65000:10010 khi gửi route
  vni 10020 l2                                         # L2VNI của VLAN 20
    rd auto                                            # Tự sinh RD
    route-target import auto                           # Nhận route mang RT 65000:10020
    route-target export auto                           # Gắn RT 65000:10020 khi gửi route

# --- Chỉ Border-Leaf: ra Internet ---
interface Ethernet1/3                                  # Cổng nối Router-Bien
  no switchport                                        # Cổng Layer 3
  vrf member TENANT-A                                  # Đưa cổng vào VRF (gõ trước ip address)
  ip address 192.168.99.2/24                           # IP phía Border-Leaf trên link ra router
  no shutdown                                          # Bật cổng

vrf context TENANT-A                                   # Quay lại cấu hình VRF
  ip route 0.0.0.0/0 192.168.99.1                      # Default route trong VRF trỏ về Router-Bien

route-map RM-DEFAULT-ROUTE permit 10                   # Route-map cho phép tất cả khi redistribute static

router bgp 65000                                       # Quay lại BGP
  vrf TENANT-A                                         # Trong VRF
    address-family ipv4 unicast                        # Route IPv4
      redistribute static route-map RM-DEFAULT-ROUTE   # Đưa default route static vào BGP
      default-information originate                    # Bắt buộc có để BGP quảng bá được 0.0.0.0/0
```

## 6. Router-Bien (IOS)

```
hostname Router-Bien                                         # Đặt tên thiết bị
interface Ethernet0/0                                        # Cổng nối Border-Leaf
 ip address 192.168.99.1 255.255.255.0                       # IP phía router trên link tới Border-Leaf
 ip nat inside                                               # Phía mạng nội bộ
 no shutdown                                                 # Bật cổng
interface Ethernet0/1                                        # Cổng nối VPC Internet
 ip address 113.0.12.1 255.255.255.0                         # IP gateway của mạng Internet
 ip nat outside                                              # Phía mạng ngoài
 no shutdown                                                 # Bật cổng
ip route 192.168.0.0 255.255.0.0 192.168.99.2                # Route chiều về tới các subnet host qua Border-Leaf
access-list 1 permit any                                     # ACL chọn lưu lượng được NAT
ip nat inside source list 1 interface Ethernet0/1 overload   # PAT: đổi IP nguồn thành IP cổng e0/1
```

## 7. Các VPC

```
# VPC6
ip 192.168.10.6/24 192.168.10.254    # Đặt IP và gateway
save                                 # Lưu cấu hình
# VPC7
ip 192.168.20.7/24 192.168.20.254    # Đặt IP và gateway
save                                 # Lưu cấu hình
# VPC9
ip 192.168.10.9/24 192.168.10.254    # Đặt IP và gateway
save                                 # Lưu cấu hình
# VPC10
ip 192.168.20.10/24 192.168.20.254   # Đặt IP và gateway
save                                 # Lưu cấu hình
# VPC Internet
ip 113.0.12.2/24 113.0.12.1          # Đặt IP và gateway (router)
save                                 # Lưu cấu hình
```

## 8. Kiểm tra

```
show ip ospf neighbors                       # Phải thấy neighbor ở trạng thái FULL
show running-config | include "ip address"   # Soát mask: /30 cho uplink, /32 cho loopback
show bgp l2vpn evpn summary                  # Các phiên BGP phải Established
show nve vni                                 # 10010, 10020, 50000 phải Up
show nve peers                               # Thấy các VTEP khác
show ip route vrf TENANT-A                   # Leaf phải có 0.0.0.0/0 qua 10.5.5.5
show l2route mac all                         # MAC học từ xa có Prod là BGP
ping 113.0.12.2                              # Trên VPC6: ping thử ra Internet
show ip nat translations                     # Trên Router-Bien: xem bảng NAT
copy running-config startup-config           # Lưu cấu hình trên N9K
write memory                                 # Lưu cấu hình trên Router-Bien
```

Câu 1: Từ SVI Vlan10 thì nó sẽ dùng 0000.2222.3333 còn cổng e1/3 thì nó dùng MAC của cổng e1/3 hay hiểu là chính địa chỉ MAC của nó vì một cái là đang trong anycast còn 1 cái là đi ra ngoài nối với Router biên. Câu 2: Như này ta có thể thấy L3VNI 50000 vẫn up nên vẫn có thể ping khác vlan, ta thấy Border-Leaf vẫn có route đến 113.0.12.2 trong vrf TENANT-A nhưng VPC6 lại không ping được 113.0.12.2 thì lỗi 100% do con Border-Leaf, có thể là do int vlan 50 của Border-Leaf chưa cấu hình vrf hay quên cấu hình ip forwarding, mình dùng câu lệnh show running-config nv overlay để xem cấu hình, nếu thiếu thì cấu hình thêm. Câu 3: a) lúc này bảng ARP của VPC6 vẫn giữ nguyên vì cho dug nó gửi ARP request lên Leaf2 thì nó vẫn sẽ có MAC 0000.2222.3333, b) Gateway mà VPC6 dùng thì vẫn là Gateway cũ mà nó dùng là 192.168.10.254, c) route type 2 của VPC6 trong EVPN sẽ thay đổi chút thay vì nó quảng bá MAC kèm IP của host thì nó sẽ cho biết host nằm trong VTEP nào thì hiện nó đang nằm trong VTEP của Leaf2, cấu hình anycast có thể làm việc này suôn sẻ vì lúc này nó coi tầng underlay ở trên chính là 1 con switch khổng lồ và nó chỉ việc gửi gói tin lên con switch khổng lồ đó và con switch sẽ tự tính toán để gửi gói tin đến đích.

