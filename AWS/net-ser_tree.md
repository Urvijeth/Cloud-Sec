AWS Global Network
├── Edge & Delivery
│   ├── Amazon Route 53 (DNS & traffic routing) [0.6.3]
│   └── AWS Global Accelerator (anycast edge optimization) [0.6.3]
├── Core Virtual Network (Amazon VPC)
│   ├── CIDR Block (IPv4 /16–/28, IPv6) [0.6.1]
│   ├── Availability Zones (AZs)
│   │   ├── Public Subnets (routed to IGW; load balancers, bastions) [0.6.2, 0.6.7]
│   │   └── Private Subnets (apps, databases; optional outbound via NAT GW) [0.6.2, 0.6.7]
│   ├── Routing & Gateways
│   │   ├── Route Tables (local + target rules) [0.6.1, 0.6.10]
│   │   ├── Internet Gateway (IGW — bidirectional public internet) [0.6.7, 0.6.9]
│   │   ├── NAT Gateway (outbound IPv4 for private subnets) [0.6.7]
│   │   └── Virtual Private Gateway (VPN termination on VPC) [0.6.6, 0.6.9]
│   └── Private Access to AWS / SaaS
│       ├── VPC Endpoints (Gateway & Interface) [0.6.9]
│       └── AWS PrivateLink [0.6.3, 0.6.9]
├── Multi-VPC & Global Backbone
│   ├── VPC Peering (1:1 private routing across AZs/accounts/Regions) [0.6.1]
│   ├── AWS Transit Gateway (hub-and-spoke VPC/VPN/DX routing) [0.6.3, 0.6.5]
│   └── AWS Cloud WAN (centralized global WAN management) [0.6.3, 0.6.4]
├── Hybrid & Remote Connectivity
│   ├── AWS Direct Connect (dedicated private fiber link) [0.6.3, 0.6.6]
│   ├── AWS Site-to-Site VPN (encrypted IPsec tunnels) [0.6.3, 0.6.6]
│   ├── AWS Client VPN (remote user access) [0.6.3, 0.6.6]
│   └── AWS Interconnect (remote locations / other CSPs) [0.6.3]
└── Security & Observability
    ├── Network ACLs (subnet-level, stateless, allow/deny) [0.6.7, 0.6.8]
    ├── Security Groups (ENI/instance-level, stateful, allow rules) [0.6.7, 0.6.8]
    ├── AWS Network Firewall & Gateway Load Balancer [0.6.3, 0.6.5]
    ├── AWS Shield, AWS WAF & AWS Firewall Manager [0.6.3]
    └── VPC Flow Logs & VPC Traffic Mirroring [0.6.3]
