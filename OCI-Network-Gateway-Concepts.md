# OCI Network Gateway Concepts

InternetGateway:
  definition: >
    An Internet Gateway is a virtual router that provides a path for traffic between a VCN and the internet.
    It allows resources (e.g., compute instances) in public subnets to initiate connections to the internet and receive responses.
  use_case: >
    Used when your instance needs full internet access (e.g., for updates, software installations).
  requirements:
    - Must be attached to a VCN.
    - Must have proper route rules in the route table.
    - The subnet must be public and have a public IP.
  route_rule_example:
    destination: 0.0.0.0/0
    target: Internet Gateway

ServiceGateway:
  definition: >
    A Service Gateway allows private access from a VCN to Oracle Cloud services without exposing the traffic to the internet.
    It enables access to services like Object Storage, Autonomous DB, etc., over Oracle’s internal network.
  use_case: >
    Used when you want secure, private access to Oracle services without a public IP.
  requirements:
    - Attach to the VCN.
    - Add route rule pointing to the service CIDR.
    - No public IP needed on instances.
  route_rule_example:
    destination: all-oracle-services-in-region
    target: Service Gateway

DynamicRoutingGateway:
  definition: >
    A DRG (Dynamic Routing Gateway) is a virtual router that provides a path for private network traffic between a VCN and resources outside the VCN.
    Commonly used for on-premise connectivity via VPN or FastConnect.
  use_case: >
    Used to establish hybrid cloud or multi-cloud architecture.
  requirements:
    - Attach to VCN.
    - Configure Route Tables and Route Rules.
    - Required for Site-to-Site VPN or FastConnect.
  route_rule_example:
    destination: on-premise CIDR
    target: Dynamic Routing Gateway
