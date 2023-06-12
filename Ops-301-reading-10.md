# How can one host within a VPC any services that need to be public?
* Set up a VPC
* Launch an instance
* Allocate a public IP
* Configure security groups
* Modify network access control lists
* Update DNS settings
* Test accessibility
# What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
## Public
* Web servers
* Load balancers
* API gateways
* DNS servers
* Public-facing databases
## Private
* Application servers
* Database servers
* Internal APIs
* Message queues
* Internal tools or services
# What are the trade-offs of using a VPC vs traditional infrastructure?
* Scalability and Flexibility
* Cost
* Management and Control
* Security
* Dependency on Service Provider
* Technical Expertise
* Internet Connectivity 

# Citation
* https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/