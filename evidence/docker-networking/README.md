# Docker Networking and Security Testing

## Objective

Configure and validate container networking for the Mi Equipo
application infrastructure, including service discovery,
network segmentation and communication restrictions.

## Activities Performed

- Created a dedicated Docker bridge network.
- Inspected IP addressing and Linux routing tables.
- Deployed temporary Alpine Linux containers.
- Verified virtual Ethernet interfaces.
- Tested bidirectional ICMP connectivity.
- Validated embedded DNS resolution.
- Configured separate network segments.
- Investigated a missing HTTP service dependency.
- Implemented and verified remediation.
- Tested TCP service isolation.
- Removed temporary testing resources.
- Created a VirtualBox recovery snapshot.

## Outcome

Container communication and DNS resolution were successfully
validated within the application network.

Cross-network connectivity tests demonstrated isolation
for the tested ICMP and TCP traffic.
