# TOPOLOGI JARINGAN CISCO - GEDUNG SEKOLAH 3 LANTAI
# FORMAT: YAML UNTUK OTOMASI CISCO IOS / PACKET TRACER API

metadata:
  target_application: "Cisco Packet Tracer"
  topology_name: "Infrastruktur_Gedung_Utama_Sekolah"
  author: "Network Engineer AI"

devices:
  edge_layer:
    - name: "Router_Edge"
      model: "Cisco ISR 4331"
      interfaces:
        - name: "GigabitEthernet0/0/0"
          description: "Koneksi ke ISP-1 Utama Fiber"
          ip_address: "202.158.3.2"
          subnet_mask: "255.255.255.252"
        - name: "GigabitEthernet0/0/1"
          description: "Koneksi ke ISP-2 Backup Dedicated"
          ip_address: "103.52.12.2"
          subnet_mask: "255.255.255.252"
        - name: "GigabitEthernet0/0/2"
          description: "Koneksi ke Outside Firewall"
          ip_address: "192.168.1.1"
          subnet_mask: "255.255.255.252"

  security_layer:
    - name: "Firewall_ASA"
      model: "Cisco ASA 5506X"
      interfaces:
        - name: "GigabitEthernet1/1"
          type: "inside"
          ip_address: "192.168.2.1"
          subnet_mask: "255.255.255.252"
        - name: "GigabitEthernet1/2"
          type: "outside"
          ip_address: "192.168.1.2"
          subnet_mask: "255.255.255.252"

  core_layer:
    - name: "Core_Switch"
      model: "Cisco Catalyst 3650"
      location: "Ruang Server Lantai 1"
      vlan_database:
        10: { name: "Management_TU_Kepsek", subnet: "192.168.10.0/24", gateway: "192.168.10.1" }
        20: { name: "Teachers_Wireless", subnet: "192.168.20.0/24", gateway: "192.168.20.1" }
        30: { name: "Lab_Jurusan_A", subnet: "192.168.30.0/26", gateway: "192.168.30.1" }
        40: { name: "Lab_Jurusan_B", subnet: "192.168.40.0/26", gateway: "192.168.40.1" }
        50: { name: "Lab_Jurusan_C", subnet: "192.168.50.0/26", gateway: "192.168.50.1" }
        60: { name: "Lab_Jurusan_D", subnet: "192.168.60.0/26", gateway: "192.168.60.1" }
        100: { name: "Server_Farm", subnet: "10.10.10.0/24", gateway: "10.10.10.1" }

  distribution_layer:
    - name: "Dist_Switch_F1"
      model: "Cisco Catalyst 2960"
      uplink: "Core_Switch"
      location: "Lantai 1"
    - name: "Dist_Switch_F2"
      model: "Cisco Catalyst 2960"
      uplink: "Core_Switch"
      location: "Lantai 2"
    - name: "Dist_Switch_F3"
      model: "Cisco Catalyst 2960"
      uplink: "Core_Switch"
      location: "Lantai 3"

  server_farm:
    - name: "Server_Dapodik"
      ip: "10.10.10.10"
      gateway: "10.10.10.1"
      connected_to: "Core_Switch"
    - name: "Server_E_Learning"
      ip: "10.10.10.11"
      gateway: "10.10.10.1"
      connected_to: "Core_Switch"
    - name: "Server_Active_Directory"
      ip: "10.10.10.12"
      gateway: "10.10.10.1"
      connected_to: "Core_Switch"

physical_connections:
  - link: [ "Router_Edge:GigabitEthernet0/0/2", "Firewall_ASA:GigabitEthernet1/2" ]
  - link: [ "Firewall_ASA:GigabitEthernet1/1", "Core_Switch:GigabitEthernet1/0/1" ]
  - link: [ "Core_Switch:GigabitEthernet1/0/21", "Dist_Switch_F1:GigabitEthernet0/1" ]
  - link: [ "Core_Switch:GigabitEthernet1/0/22", "Dist_Switch_F2:GigabitEthernet0/1" ]
  - link: [ "Core_Switch:GigabitEthernet1/0/23", "Dist_Switch_F3:GigabitEthernet0/1" ]

logical_access_ports:
  floor_1:
    switch: "Dist_Switch_F1"
    allocations:
      - ports: "FastEthernet0/1-5"
        vlan: 10
        description: "Ruang Kepala Sekolah & Wakasek"
      - ports: "FastEthernet0/6-15"
        vlan: 10
        description: "Ruang Tata Usaha"
  floor_2:
    switch: "Dist_Switch_F2"
    allocations:
      - ports: "FastEthernet0/1-10"
        vlan: 20
        description: "Ruang Guru PC"
      - ports: "FastEthernet0/11"
        vlan: 20
        description: "Cisco AP Guru Wireless"
  floor_3:
    switch: "Dist_Switch_F3"
    allocations:
      - ports: "FastEthernet0/1-12"
        vlan: 30
        description: "Lab Jurusan A (36 Client via Sub-Access Switch)"
      - ports: "FastEthernet0/13-24"
        vlan: 40
        description: "Lab Jurusan B"
