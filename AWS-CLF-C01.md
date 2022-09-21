**AWS Certified Cloud Practitioner** 2022

# The Cloud

On-demand resources and applications through the Internet pay-as-you-go.

## Benefits

1. Trade upfront expenses to variable expenses instead.
2. Stop spending money in data centers.
3. Stop guessing capacity.
4. Benefit from massive economies: aggregated use from many customers gives us lower pay-as-you-go.
5. Speed in deploying apps.
6. Go global in minutes.

In other words:

* Reduced:
  * Hardware costs
  * Operational costs
  * Deployment costs
* Increased:
  * Resiliency
  * Performance
  * Capacity

## Models of service

Deployment models:
* On-premises
* All in the cloud
* Hybrid deployment

Service models:
* IaaS: customers manage the infrastructure (network + compute + storage) and their applications.
* Paas: customers only manage their applications.
* Saas: customers are only users of the applications.

* EC2

  Virtual machines.

  Instance types:

  1. General purpose
  2. Compute optimized
  3. Memory optimized
  4. Accelerated computing
  5. Storage optimized

  Pricing:

  1. On-Demand
  2. Savings Plans
  3. Reserved Instances
  4. Spot Instances
  5. Dedicated Hosts

# Shared Responsibility Model

[AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model)

* Amazon takes care of the security **of** the cloud. It manages the services and the hardware.
* The customers take care of the security **in** the cloud. They manage their own data encryption and integrity.

# Regions and availability zones

[AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure)

* Region:
  * physical boundary with AWS data centers
  * contains one or more AZs located in different areas within the same region
* Availability zone:
  * 1-6 data centers independent of other AZs in the same region
  * redundant power and networking
  * multiple availability zones are withing a region
* Edge location
  * data center that provides the lowest latency to the user requests
  * they are used by [Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide), a global Content Delivery Network service

---

[Links](https://github.com/arongaldon/AWS-Certifications/wiki/AWS-CLF-C01-Links)

