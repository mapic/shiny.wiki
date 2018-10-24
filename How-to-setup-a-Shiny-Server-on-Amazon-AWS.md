## Create an EC2 instance on Amazon AWS
1. Log in to your Amazon AWS console.
2. Create an EC2 instance:
    - Instance type: `t3.medium` with 2 vCPUs and 4GB RAM. (This is sufficient for a medium-use Shiny Server)
    - OS: Ubuntu 18.04 LTS
    - EBS storage: 8-30GB
    - Open inbound ports: 80, 22, 2222, 443
    - Open outbound ports: All
3. Create an Elastic IP and associate it with your newly created instance
4. Log in to your instance with your SSH keys (created when instance was created)

