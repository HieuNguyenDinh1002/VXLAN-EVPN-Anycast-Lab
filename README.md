# VXLAN-EVPN-Anycast-Lab
## Sơ đồ mô hình

<img width="1140" height="841" alt="image" src="https://github.com/user-attachments/assets/70738018-3d43-4b35-ba25-e1a68d718eec" />

## Tổng quan
 
Dự án xây dựng một mạng data center theo kiến trúc **Spine-Leaf** bằng công nghệ **VXLAN BGP EVPN** trên Cisco Nexus 9000v. Mô hình giải quyết ba bài toán thường gặp trong data center:
 
1. **Kéo giãn L2** giữa các Leaf: host cùng VLAN ở hai Leaf khác nhau vẫn nằm chung một mạng.
2. **Định tuyến giữa các VLAN** ngay tại Leaf gần host, không phải đi vòng qua một gateway tập trung.
3. **Kết nối ra ngoài** qua một Border-Leaf, dùng default route và NAT.
 
| Hạng mục | Lựa chọn |
|---|---|
| Nền tảng | Cisco Nexus 9000v (NX-OS) trên EVE-NG |
| Kiến trúc | 2 Spine, 2 Leaf, 1 Border-Leaf |
| Underlay | OSPF process 1, area 0 |
| Overlay | VXLAN, control plane BGP EVPN |
| BGP | iBGP AS 65000, hai Spine là Route Reflector |
| Xử lý BUM | Ingress replication (protocol bgp), không cần multicast |
| Định tuyến VLAN | Symmetric IRB với L3VNI 50000, VRF TENANT-A |
| Gateway | Anycast Gateway 192.168.10.254 và 192.168.20.254 |
| Đường ra ngoài | Border-Leaf, default route, Router-Bien làm PAT |
| Thiết bị | 5 Nexus 9000v, 1 router, 5 VPCS |
 
## Kỹ năng thể hiện
 
- Thiết kế và triển khai underlay L3 bằng OSPF, peering BGP qua loopback.
- Cấu hình iBGP EVPN với Route Reflector, hiểu vai trò của `send-community extended` và Route Target.
- Triển khai VXLAN L2VNI, L3VNI (symmetric IRB) và Anycast Gateway phân tán.
- Quảng bá default route từ Border-Leaf vào fabric qua EVPN, kết hợp PAT ở router biên.
- Kiểm tra theo từng lớp (underlay, control plane, data plane) và xử lý sự cố.
- Viết tài liệu kỹ thuật: bảng địa chỉ, giải thích từng dòng cấu hình, kế hoạch kiểm thử.

## Bảng địa chỉ
 
### Thiết bị và loopback
 
| Thiết bị | Vai trò | Loopback0 | Router-ID |
|---|---|---|---|
| Spine1 | Spine, Route Reflector | 10.1.1.1/32 | 10.1.1.1 |
| Spine2 | Spine, Route Reflector | 10.2.2.2/32 | 10.2.2.2 |
| Leaf1 | Leaf, VTEP | 10.3.3.3/32 | 10.3.3.3 |
| Leaf2 | Leaf, VTEP | 10.4.4.4/32 | 10.4.4.4 |
| Border-Leaf | Leaf, VTEP, cửa ra ngoài | 10.5.5.5/32 | 10.5.5.5 |
 
### Link underlay (/30 điểm-điểm)
 
| Link | Mạng | Đầu Spine | Đầu Leaf |
|---|---|---|---|
| Spine1 E1/1 ↔ Leaf1 E1/1 | 10.0.1.0/30 | 10.0.1.1 | 10.0.1.2 |
| Spine1 E1/2 ↔ Leaf2 E1/1 | 10.0.1.4/30 | 10.0.1.5 | 10.0.1.6 |
| Spine1 E1/3 ↔ Border-Leaf E1/1 | 10.0.1.8/30 | 10.0.1.9 | 10.0.1.10 |
| Spine2 E1/1 ↔ Leaf1 E1/2 | 10.0.2.0/30 | 10.0.2.1 | 10.0.2.2 |
| Spine2 E1/2 ↔ Leaf2 E1/2 | 10.0.2.4/30 | 10.0.2.5 | 10.0.2.6 |
| Spine2 E1/3 ↔ Border-Leaf E1/2 | 10.0.2.8/30 | 10.0.2.9 | 10.0.2.10 |
 
### Host và đường ra ngoài
 
| Thiết bị | IP | Gateway | Cổng nối |
|---|---|---|---|
| VPC6 (VLAN 10) | 192.168.10.6/24 | 192.168.10.254 | Leaf1 E1/3 |
| VPC7 (VLAN 20) | 192.168.20.7/24 | 192.168.20.254 | Leaf1 E1/4 |
| VPC9 (VLAN 10) | 192.168.10.9/24 | 192.168.10.254 | Leaf2 E1/3 |
| VPC10 (VLAN 20) | 192.168.20.10/24 | 192.168.20.254 | Leaf2 E1/4 |
| Router-Bien e0/0 | 192.168.99.1/24 | | Border-Leaf E1/3 (192.168.99.2/24) |
| VPC Internet | 113.0.12.2/24 | 113.0.12.1 | Router-Bien e0/1 (113.0.12.1/24) |
 
### VLAN, VNI và tham số overlay
 
| Thành phần | Giá trị | Ghi chú |
|---|---|---|
| VLAN 10, L2VNI | 10010 | Subnet 192.168.10.0/24 |
| VLAN 20, L2VNI | 10020 | Subnet 192.168.20.0/24 |
| VLAN 50, L3VNI | 50000 | VLAN đệm cho VRF, không có host |
| VRF | TENANT-A | Có trên Leaf1, Leaf2, Border-Leaf |
| Anycast gateway MAC | 0000.2222.3333 | Giống nhau trên mọi VTEP |
| BGP AS | 65000 | iBGP |
 
## Thiết kế và lý do lựa chọn
 
| Quyết định | Lý do |
|---|---|
| OSPF area 0 làm underlay | Quảng bá loopback để các VTEP thấy nhau, hội tụ nhanh, tự chia tải ECMP qua hai Spine. |
| iBGP với Spine là Route Reflector | iBGP không phản xạ route giữa các neighbor, nên không có RR thì phải full-mesh. Với RR, mỗi Leaf chỉ cần peer với hai Spine. |
| Peering bằng loopback (`update-source loopback0`) | Phiên BGP không phụ thuộc một link vật lý; còn đường khác thì phiên vẫn sống. |
| `send-community extended` | Route Target nằm trong extended community; thiếu nó thì Leaf không import được route EVPN. |
| Next-hop giữ nguyên khi Spine phản xạ | Tunnel VXLAN dựng trực tiếp giữa các Leaf, Spine chỉ chuyển gói IP bên ngoài (nên Spine không phải VTEP). |
| Ingress replication (`protocol bgp`) | Xử lý BUM bằng unicast, không cần cấu hình multicast PIM ở underlay. |
| Symmetric IRB với L3VNI 50000 | Leaf chỉ cần các VLAN có host của nó cộng với L3VNI chung; gói được định tuyến ở cả hai đầu. |
| Anycast Gateway (cùng IP, cùng MAC ảo) | Gateway phân tán: host luôn có gateway ngay trên Leaf kề, định tuyến tại chỗ, không hairpin. |
| `redistribute direct` kèm route-map | Đưa subnet của VRF vào BGP để quảng bá qua EVPN. |
| Default route ở Border-Leaf, quảng bá bằng `redistribute static` và `default-information originate` | Các Leaf học đường ra ngoài từ một nơi, không cần static route ở từng Leaf. |
| PAT ở Router-Bien | Dải 192.168.x.x là địa chỉ riêng, cần đổi sang IP của cổng ngoài trước khi ra Internet. |
 
## Luồng hoạt động
 
### Control plane (EVPN)
 
| Loại route | Nội dung | Dùng để |
|---|---|---|
| Type 2 (MAC/IP) | MAC và IP của host | Học MAC, IP của host ở xa và tạo route /32 |
| Type 3 (Inclusive Multicast) | VTEP nào tham gia VNI nào | Dựng danh sách nhân bản BUM cho ingress replication |
| Type 5 (IP Prefix) | Prefix IP, ví dụ 0.0.0.0/0 | Quảng bá subnet và default route |
 
### Data plane (VXLAN)
 
Gói của host được bọc thêm Ethernet ngoài, IP ngoài (nguồn và đích là loopback của hai VTEP), UDP (cổng đích 4789) và header VXLAN chứa VNI. Phần bọc thêm này khoảng 50 byte.
 
| Tình huống | Đường đi |
|---|---|
| VPC6 → VPC9 (cùng VLAN 10, khác Leaf) | Bridging qua **L2VNI 10010** từ Leaf1 sang Leaf2. |
| VPC6 → VPC7 (khác VLAN, cùng Leaf) | Leaf1 định tuyến trong VRF TENANT-A ngay tại Anycast Gateway, không cần VXLAN. |
| VPC6 → VPC10 (khác VLAN, khác Leaf) | Leaf1 định tuyến, đóng gói bằng **L3VNI 50000** gửi sang Leaf2, Leaf2 mở gói và định tuyến vào VLAN 20. |
| VPC6 → VPC Internet | Leaf1 theo default route (next-hop 10.5.5.5), đóng gói L3VNI 50000 tới Border-Leaf, ra Router-Bien, PAT rồi tới 113.0.12.2. |
 
```mermaid
sequenceDiagram
    participant VPC6 as VPC6 (VLAN 10)
    participant L1 as Leaf1
    participant SP as Spine
    participant L2 as Leaf2
    participant VPC10 as VPC10 (VLAN 20)
 
    VPC6->>L1: Gói IP tới 192.168.20.10, gateway 192.168.10.254
    Note over L1: Anycast Gateway, tra bảng VRF TENANT-A
    L1->>SP: VXLAN VNI 50000, 10.3.3.3 đến 10.4.4.4
    SP->>L2: Định tuyến gói IP bên ngoài (underlay)
    Note over L2: Mở VXLAN, định tuyến sang VLAN 20
    L2->>VPC10: Khung Ethernet VLAN 20
```
 
## Cấu hình chi tiết

### 1. Spine1

```
hostname Spine1                   
feature ospf                     
feature bgp                       
nv overlay evpn                   # Bật EVPN control plane, cần để dùng address-family l2vpn evpn

router ospf 1                     
  router-id 10.1.1.1              

interface loopback0               # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.1.1.1/32          
  ip router ospf 1 area 0.0.0.0   # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1             
  no switchport                
  ip address 10.0.1.1/30         
  ip router ospf 1 area 0.0.0.0  
  no shutdown                     

interface Ethernet1/2          
  no switchport                  
  ip address 10.0.1.5/30        
  ip router ospf 1 area 0.0.0.0   
  no shutdown                     

interface Ethernet1/3             
  no switchport                 
  ip address 10.0.1.9/30         
  ip router ospf 1 area 0.0.0.0   
  no shutdown                     

router bgp 65000                  # Chạy BGP AS 65000 (iBGP, cùng AS với các Leaf)
  router-id 10.1.1.1              
  neighbor 10.3.3.3               
    remote-as 65000               
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.4.4.4               
    remote-as 65000               
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.5.5.5               
    remote-as 65000               
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
```

### 2. Spine2

```
hostname Spine2                   
feature ospf                    
feature bgp                   
nv overlay evpn                 

router ospf 1                     # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.2.2.2              # Định danh OSPF, đặt trùng IP loopback0

interface loopback0               # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.2.2.2/32         
  ip router ospf 1 area 0.0.0.0   # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1            
  no switchport                   
  ip address 10.0.2.1/30          
  ip router ospf 1 area 0.0.0.0   
  no shutdown                    

interface Ethernet1/2           
  no switchport                   
  ip address 10.0.2.5/30          
  ip router ospf 1 area 0.0.0.0   
  no shutdown                     

interface Ethernet1/3            
  no switchport                  
  ip address 10.0.2.9/30          
  ip router ospf 1 area 0.0.0.0   
  no shutdown                     

router bgp 65000                  # Chạy BGP AS 65000 (iBGP, cùng AS với các Leaf)
  router-id 10.2.2.2             
  neighbor 10.3.3.3              
    remote-as 65000              
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.4.4.4               
    remote-as 65000               
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
  neighbor 10.5.5.5               
    remote-as 65000             
    update-source loopback0       
    address-family l2vpn evpn     # Trao đổi route EVPN với peer này
      send-community extended     # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
      route-reflector-client      # Spine phản xạ route EVPN cho peer này (làm Route Reflector)
```

### 3. Leaf1

```
hostname Leaf1                                       
# --- Bật tính năng ---
feature ospf                                           
feature bgp                                         
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.3.3.3                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                    # Loopback: luôn up, dùng làm router-id, nguồn phiên BGP và nguồn VTEP
  ip address 10.3.3.3/32                               
  ip router ospf 1 area 0.0.0.0                        # Quảng bá loopback vào OSPF area 0

interface Ethernet1/1                                  
  no switchport                                      
  ip address 10.0.1.2/30                              
  ip router ospf 1 area 0.0.0.0                        
  no shutdown                                        

interface Ethernet1/2                                
  no switchport                                      
  ip address 10.0.2.2/30                               
  ip router ospf 1 area 0.0.0.0                     
  no shutdown                                       

# --- VLAN và VNI ---
vlan 10                                                # Tạo VLAN 10
  vn-segment 10010                                     # Ánh xạ VLAN 10 sang L2VNI 10010
vlan 20                                                # Tạo VLAN 20
  vn-segment 10020                                     # Ánh xạ VLAN 20 sang L2VNI 10020
vlan 50                                                # VLAN dành cho L3VNI, không có host
  vn-segment 50000                                     # Ánh xạ VLAN 50 sang L3VNI 50000

# --- Cổng nối VPC ---
interface Ethernet1/3                            
  switchport                                    
  switchport mode access                           
  switchport access vlan 10                      
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                   

interface Ethernet1/4                            
  switchport                                           
  switchport mode access                             
  switchport access vlan 20                       
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                       

# --- VRF Tenant ---
vrf context TENANT-A                                   # Tạo VRF (bảng định tuyến riêng của tenant)
  vni 50000                                            # L3VNI của VRF, phải giống nhau trên mọi VTEP
  rd auto                                              # Tự sinh Route Distinguisher
  address-family ipv4 unicast                          # Cấu hình cho route IPv4 của VRF
    route-target both auto evpn                        # Tự sinh RT 65000:50000, vừa import vừa export qua EVPN

# --- Anycast Gateway ---
fabric forwarding anycast-gateway-mac 0000.2222.3333   # MAC ảo dùng chung cho gateway, giống nhau trên mọi VTEP

interface Vlan10                                     
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                         

interface Vlan20                                     
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                         

interface Vlan50                                     
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                        

# --- VTEP ---
interface nve1                                         # Interface VTEP, đóng và mở gói VXLAN
  host-reachability protocol bgp                       # Học VTEP và host từ xa qua BGP EVPN
  source-interface loopback0                           # IP nguồn của tunnel là loopback0
  member vni 10010-10020                               # Đưa các L2VNI vào tunnel (chỉ 10010 và 10020 có VLAN thật)
    ingress-replication protocol bgp                   # Gửi BUM bằng cách nhân bản unicast tới các VTEP học qua BGP
  member vni 50000 associate-vrf                       # Khai báo 50000 là L3VNI của VRF
  no shutdown                                         

# --- BGP EVPN ---
route-map RM-CONNECTED permit 10                       # Route-map không có match, cho phép tất cả (NX-OS bắt buộc có khi redistribute)

router bgp 65000                                       # Chạy BGP AS 65000
  router-id 10.3.3.3                                                      
  neighbor 10.1.1.1                                    # Peer BGP với Spine1 (qua loopback)
    remote-as 65000                                    
    update-source loopback0                            
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                   
    remote-as 65000                                   
    update-source loopback0                            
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

### 4. Leaf2

```
hostname Leaf2                                        
# --- Bật tính năng ---
feature ospf                                          
feature bgp                                         
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.4.4.4                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                  
  ip address 10.4.4.4/32                             
  ip router ospf 1 area 0.0.0.0                       

interface Ethernet1/1                                 
  no switchport                                        
  ip address 10.0.1.6/30                              
  ip router ospf 1 area 0.0.0.0                       
  no shutdown                                          

interface Ethernet1/2                                 
  no switchport                                       
  ip address 10.0.2.6/30                             
  ip router ospf 1 area 0.0.0.0                      
  no shutdown                                         

# --- VLAN và VNI ---
vlan 10                                                # Tạo VLAN 10
  vn-segment 10010                                     # Ánh xạ VLAN 10 sang L2VNI 10010
vlan 20                                                # Tạo VLAN 20
  vn-segment 10020                                     # Ánh xạ VLAN 20 sang L2VNI 10020
vlan 50                                                # VLAN dành cho L3VNI, không có host
  vn-segment 50000                                     # Ánh xạ VLAN 50 sang L3VNI 50000

# --- Cổng nối VPC ---
interface Ethernet1/3                             
  switchport                                        
  switchport mode access                             
  switchport access vlan 10                          
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                    

interface Ethernet1/4                               
  switchport                                           
  switchport mode access                             
  switchport access vlan 20                       
  spanning-tree port type edge                         # Cổng nối host, bỏ qua chờ STP
  no shutdown                                        

# --- VRF Tenant ---
vrf context TENANT-A                                   # Tạo VRF (bảng định tuyến riêng của tenant)
  vni 50000                                            # L3VNI của VRF, phải giống nhau trên mọi VTEP
  rd auto                                              # Tự sinh Route Distinguisher
  address-family ipv4 unicast                          # Cấu hình cho route IPv4 của VRF
    route-target both auto evpn                        # Tự sinh RT 65000:50000, vừa import vừa export qua EVPN

# --- Anycast Gateway ---
fabric forwarding anycast-gateway-mac 0000.2222.3333   # MAC ảo dùng chung cho gateway, giống nhau trên mọi VTEP

interface Vlan10                                     
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                   

interface Vlan20                                     
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                      

interface Vlan50                                     
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                        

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

router bgp 65000                                     
  router-id 10.4.4.4                                 
  neighbor 10.1.1.1                                 
    remote-as 65000                                  
    update-source loopback0                           
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                    
    remote-as 65000                                   
    update-source loopback0                           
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

### 5. Border-Leaf

```
hostname Border-Leaf                                   
# --- Bật tính năng ---
feature ospf                                         
feature bgp                                          
feature interface-vlan                                 # Cho phép tạo SVI (interface Vlan10...)
feature vn-segment-vlan-based                          # Cho phép gán VNI cho VLAN
feature nv overlay                                     # Bật VXLAN, tạo được interface nve1
feature fabric forwarding                              # Bật Anycast Gateway
nv overlay evpn                                        # Bật EVPN control plane

# --- Underlay ---
router ospf 1                                          # Tạo tiến trình OSPF số 1 (underlay)
  router-id 10.5.5.5                                   # Định danh OSPF, đặt trùng IP loopback0

interface loopback0                                   
  ip address 10.5.5.5/32                              
  ip router ospf 1 area 0.0.0.0                      

interface Ethernet1/1                              
  no switchport                                      
  ip address 10.0.1.10/30                         
  ip router ospf 1 area 0.0.0.0                      
  no shutdown                                        

interface Ethernet1/2                                 
  no switchport                                    
  ip address 10.0.2.10/30                            
  ip router ospf 1 area 0.0.0.0                      
  no shutdown                                       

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

interface Vlan10                                      
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.10.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                       

interface Vlan20                                       
  vrf member TENANT-A                                  # Đưa SVI vào VRF (gõ trước ip address)
  ip address 192.168.20.254/24                         # IP gateway, giống nhau trên mọi Leaf
  fabric forwarding mode anycast-gateway               # Dùng MAC ảo ở trên, chế độ Anycast Gateway
  no shutdown                                          

interface Vlan50                                     
  vrf member TENANT-A                                  # Thuộc VRF TENANT-A
  ip forward                                           # Cho phép định tuyến IPv4 mà không cần đặt IP
  no shutdown                                        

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

router bgp 65000                                     
  router-id 10.5.5.5                                  
  neighbor 10.1.1.1                                   
    remote-as 65000                                   
    update-source loopback0                           
    address-family l2vpn evpn                          # Trao đổi route EVPN với peer này
      send-community extended                          # Gửi kèm extended community (chứa Route Target), bắt buộc với EVPN
  neighbor 10.2.2.2                                   
    remote-as 65000                                   
    update-source loopback0                           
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
interface Ethernet1/3                                 
  no switchport                                       
  vrf member TENANT-A                                
  ip address 192.168.99.2/24                           
  no shutdown                                       

vrf context TENANT-A                                   # Quay lại cấu hình VRF
  ip route 0.0.0.0/0 192.168.99.1                      # Default route trong VRF trỏ về Router-Bien

route-map RM-DEFAULT-ROUTE permit 10                   # Route-map cho phép tất cả khi redistribute static

router bgp 65000                                       # Quay lại BGP
  vrf TENANT-A                                         # Trong VRF
    address-family ipv4 unicast                        # Route IPv4
      redistribute static route-map RM-DEFAULT-ROUTE   # Đưa default route static vào BGP
      default-information originate                    # Bắt buộc có để BGP quảng bá được 0.0.0.0/0
```

### 6. Router-Bien (IOS)

```
hostname Router-Bien                                         
interface Ethernet0/0                                       
 ip address 192.168.99.1 255.255.255.0                      
 ip nat inside                                               
 no shutdown                                               
interface Ethernet0/1                                       
 ip address 113.0.12.1 255.255.255.0                       
 ip nat outside                                             
 no shutdown                                               
ip route 192.168.0.0 255.255.0.0 192.168.99.2               
access-list 1 permit any                                    
ip nat inside source list 1 interface Ethernet0/1 overload  
```

### 7. Các VPC

```
# VPC6
ip 192.168.10.6/24 192.168.10.254    
save                                 
# VPC7
ip 192.168.20.7/24 192.168.20.254    
save                                 
# VPC9
ip 192.168.10.9/24 192.168.10.254    
save                                 
# VPC10
ip 192.168.20.10/24 192.168.20.254   
save                                 
# VPC Internet
ip 113.0.12.2/24 113.0.12.1          
save                                 
```

## 8. Kiểm tra

Kiểm tra **từ dưới lên**: lớp nào chưa đúng thì sửa ở lớp đó rồi mới đi tiếp.
 
| # | Lớp | Lệnh | Thiết bị | Kết quả mong đợi |
|---|---|---|---|---|
| 1 | Underlay | `show ip ospf neighbors` | Mọi Nexus | Neighbor ở trạng thái FULL (Spine có 3, Leaf và Border-Leaf có 2) |
| 2 | Underlay | `show running-config \| include "ip address"` | Mọi Nexus | Mask /30 cho uplink, /32 cho loopback | 
| 3 | Control plane | `show bgp l2vpn evpn summary` | Spine1, Spine2 | Cả 3 phiên Established, cột State/PfxRcd là số | 
| 4 | VXLAN | `show nve vni` | Leaf, Border-Leaf | VNI 10010, 10020 và 50000 ở trạng thái Up | 
| 5 | VXLAN | `show nve peers` | Leaf, Border-Leaf | Thấy các VTEP còn lại | 
| 6 | MAC | `show l2route mac all` | Leaf2 | MAC học từ xa có Prod là BGP | 
| 7 | VRF | `show ip route vrf TENANT-A` | Leaf1 | Có `0.0.0.0/0` qua 10.5.5.5 và các route /32 của host | 
| 8 | Data | VPC6 ping VPC9 | VPC6 | Thông (cùng VLAN, L2VNI 10010) | 
| 9 | Data | VPC7 ping VPC10 | VPC7 | Thông (cùng VLAN, L2VNI 10020) | 
| 10 | Data | VPC6 ping VPC10 | VPC6 | Thông (khác VLAN, L3VNI 50000) | 
| 11 | Ra ngoài | VPC6 ping 113.0.12.2 | VPC6 | Thông | 
| 12 | NAT | `show ip nat translations` | Router-Bien | Có bản ghi dịch từ 192.168.x.x | 
| 13 | Dự phòng | Tắt Spine1 khi đang ping | Spine1 | Ping vẫn thông qua Spine2 (ECMP) | 

## Lỗi thường gặp
 
| Triệu chứng | Nguyên nhân hay gặp | Cách xử lý |
|---|---|---|
| BGP ở trạng thái Idle hoặc Active | OSPF chưa thông tới loopback của peer, hoặc thiếu `update-source loopback0` | Kiểm tra `show ip ospf neighbors`, ping giữa hai loopback |
| Các VNI đều Down | Quên `no shutdown` ở `interface nve1`, hoặc thiếu `feature nv overlay` / `feature vn-segment-vlan-based` | Kiểm tra `show nve vni` và cấu hình `nve1` |
| Leaf không nhận route EVPN của nhau | Thiếu `send-community extended` ở một phía | Kiểm tra neighbor trên cả Spine lẫn Leaf |
| Cùng VLAN không ping được | Thiếu `member vni` hoặc `ingress-replication`, hoặc `vn-segment` hai Leaf khác nhau | Đối chiếu `show nve vni` và `show running-config vlan` |
| Cùng VLAN thông, khác VLAN không | Thiếu L3VNI: `vni 50000` trong VRF, `ip forward` ở `Vlan50`, hoặc `associate-vrf` | Kiểm tra `show nve vni` có dòng L3 [TENANT-A] |
| Mất IP sau khi đổi VRF của SVI | `vrf member` xóa IP trên interface | Gõ `vrf member` trước `ip address` |
| Leaf không có default route | Thiếu `redistribute static` hoặc `default-information originate` ở Border-Leaf | Kiểm tra `show ip route vrf TENANT-A` trên Border-Leaf; một số phiên bản NX-OS cần thêm `advertise l2vpn evpn` trong `address-family ipv4 unicast` của VRF |
| Fabric thông nhưng không ra Internet | Router-Bien thiếu route `192.168.0.0/16` hoặc `ip nat inside/outside` sai cổng | Kiểm tra `show ip nat translations` |
| Báo lỗi khi dán cấu hình | Chú thích cuối dòng chưa được bỏ | Dùng lệnh `sed` ở phần Cấu hình chi tiết |

## Tác giả
 
- **Họ tên:** Nguyễn Đình Hiếu
- **Email:** hieu.nguyendinh1002@gmail.com
