# VXLAN-EVPN-Anycast-Lab
## Sơ đồ mô hình

<img width="1140" height="841" alt="image" src="https://github.com/user-attachments/assets/70738018-3d43-4b35-ba25-e1a68d718eec" />

Tổng quan

Dự án xây dựng một mạng data center theo kiến trúc Spine-Leaf bằng công nghệ VXLAN BGP EVPN trên Cisco Nexus 9000v. Mô hình giải quyết ba bài toán thường gặp trong data center:

Kéo giãn L2 giữa các Leaf: host cùng VLAN ở hai Leaf khác nhau vẫn nằm chung một mạng.
Định tuyến giữa các VLAN ngay tại Leaf gần host, không phải đi vòng qua một gateway tập trung.
Kết nối ra ngoài qua một Border-Leaf, dùng default route và NAT.
Hạng mục	Lựa chọn
Nền tảng	Cisco Nexus 9000v (NX-OS) trên EVE-NG
Kiến trúc	2 Spine, 2 Leaf, 1 Border-Leaf
Underlay	OSPF process 1, area 0
Overlay	VXLAN, control plane BGP EVPN
BGP	iBGP AS 65000, hai Spine là Route Reflector
Xử lý BUM	Ingress replication (protocol bgp), không cần multicast
Định tuyến VLAN	Symmetric IRB với L3VNI 50000, VRF TENANT-A
Gateway	Anycast Gateway 192.168.10.254 và 192.168.20.254
Đường ra ngoài	Border-Leaf, default route, Router-Bien làm PAT
Thiết bị	5 Nexus 9000v, 1 router, 5 VPCS
Kỹ năng thể hiện
Thiết kế và triển khai underlay L3 bằng OSPF, peering BGP qua loopback.
Cấu hình iBGP EVPN với Route Reflector, hiểu vai trò của send-community extended và Route Target.
Triển khai VXLAN L2VNI, L3VNI (symmetric IRB) và Anycast Gateway phân tán.
Quảng bá default route từ Border-Leaf vào fabric qua EVPN, kết hợp PAT ở router biên.
Kiểm tra theo từng lớp (underlay, control plane, data plane) và xử lý sự cố.
Viết tài liệu kỹ thuật: bảng địa chỉ, giải thích từng dòng cấu hình, kế hoạch kiểm thử.

| Thiết bị | IP | Gateway | Cổng nối |
| --- | --- | --- | --- |
| VPC6 (VLAN 10) | 192.168.10.6/24 | 192.168.10.254 | Leaf1 E1/3 |
| VPC7 (VLAN 20) | 192.168.20.7/24 | 192.168.20.254 | Leaf1 E1/4 |
| VPC9 (VLAN 10) | 192.168.10.9/24 | 192.168.10.254 | Leaf2 E1/3 |
| VPC10 (VLAN 20) | 192.168.20.10/24 | 192.168.20.254 | Leaf2 E1/4 |
| VPC Internet | 113.0.12.2/24 | 113.0.12.1 | Router-Bien e0/1 |

## 1. Spine1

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

## 2. Spine2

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

## 3. Leaf1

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

## 4. Leaf2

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

## 5. Border-Leaf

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

## 6. Router-Bien (IOS)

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

## 7. Các VPC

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

```
show ip ospf neighbors                       # Phải thấy neighbor ở trạng thái FULL
show running-config | include "ip address"   # Soát mask: /30 cho uplink, /32 cho loopback
show bgp l2vpn evpn summary                  # Các phiên BGP phải Established
show nve vni                                 # 10010, 10020, 50000 phải Up
show nve peers                               # Thấy các VTEP khác
show ip route vrf TENANT-A                   # Leaf phải có 0.0.0.0/0 qua 10.5.5.5
show l2route mac all                         # MAC học từ xa có Prod là BGP
show ip nat translations                     # Trên Router-Bien: xem bảng NAT
copy running-config startup-config           # Lưu cấu hình trên N9K
write memory                                 # Lưu cấu hình trên Router-Bien
```


