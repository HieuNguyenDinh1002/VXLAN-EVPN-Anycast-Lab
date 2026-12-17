# VXLAN-EVPN-Anycast-Lab
Lab Spine-Leaf trên Cisco Nexus 9000 (2 Spine làm Route Reflector, 3 Leaf gồm Border) chạy Underlay OSPF và Overlay VXLAN/iBGP EVPN để mở rộng VLAN 10, 20. Các Leaf dùng Distributed Anycast Gateway kèm L3VNI 50000 (VRF TENANT-A) để định tuyến liên VLAN. Border quảng bá Default Route qua BGP ra Router NAT để các PC nội bộ đi Internet.
