# Building a Scalable and Resilient Architecture on AWS

Creating a large-scale system is a complex challenge that often requires first-principles thinking. To design an architecture that supports client needs effectively, it’s important to start with simplicity and evolve toward a more robust and reliable system over time.

Many companies begin with overly complex architectures, but in my view, it’s best to start simple and iteratively build upon it—adapting and scaling as requirements grow.

---

## VPC

The foundation is a robust Virtual Private Cloud (VPC) architecture, including:

- A three-tier setup (Public, Application, Database) across three Availability Zones (AZs)
- Public subnets with Internet Gateway access
- Security Groups to control traffic between layers
- High availability through multi-AZ deployment
- IPv4 and IPv6 support
- EFS for shared storage
- Integrated monitoring via CloudWatch

---

## Single Server Setup – EC2

Initially, I would start with a monolithic application deployed in the public subnet. For example, a WordPress instance capable of handling the early traffic. However, if this instance is stopped, it receives a new public IP, causing users to lose access. More critically, both data and files can be lost—something we must avoid from the beginning.

![VPC](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/i80tvq5ctkr59ie126ou.png)

---

## Database

A key early step is to decouple the data layer by deploying a managed database in the DB subnets. This not only isolates application logic from data but also lays the groundwork for scalability. Additionally, databases can be further configured for robustness:

![Database](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/hp38hs4fg3lza3brkpbc.png)

### Database Replication

We can start with basic replication—distributing data across multiple instances and configuring regular snapshots for backup and recovery.

### Vertical vs. Horizontal Scaling

While vertical scaling (upgrading to a larger instance) can be a quick fix, horizontal scaling (adding more instances) is typically preferred for large-scale systems due to the hard limits of vertical growth.

---

## Load Balancers

Relying on a single server for all incoming traffic is not sustainable at scale. Introducing an **Application Load Balancer (ALB)** helps distribute traffic across multiple instances, improving availability and performance.

![Application Load Balancers](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/x07vn7bq9wmeo10ai4hv.png)

---

## Cache

Caching is essential to reduce load on databases and improve response times. AWS services like **ElastiCache (Redis/Memcached)** can be used to cache expensive queries or frequently accessed data. Additionally, caching can be applied at:

- The frontend (e.g., static resources)
- API level ([API Gateway Caching](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html))

I typically use cache for non-volatile content, but care must be taken to prevent serving stale data.

---

## Content Delivery Network (CDN)

To optimize performance for global users, a CDN like **CloudFront** can serve content from edge locations closest to the user.

One caveat: caching introduces complexity, such as stale content. Fortunately, CloudFront allows **explicit cache invalidation**—whether by resource path (e.g., `/resources/*`) or individual files.

---

## Configurations

Use AWS Systems Manager Parameter Store to externalize configurations. For example, by storing your configuration data in an external service like Parameter Store, you can easily launch new servers that retrieve and use the same configurations—making it simple to replicate environments and scale consistently.

---

## Stateless Architecture

Stateless applications make scaling easier. Each instance can serve requests independently, so if one fails, another can take over seamlessly. In contrast, stateful applications (like the initial monolith) create dependencies that hinder fault tolerance and scaling.

---

## Event-Driven Architecture

To improve decoupling and resilience, I prefer asynchronous communication using messaging systems:

- **SQS** for point-to-point queues
  [SQS Developer Guide](https://docs.aws.amazon.com/es_es/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- **SNS** for publish-subscribe scenarios
  [SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

This allows components to recover gracefully if others are temporarily unavailable—avoiding ripple effects that can crash the system.

---

## Observability

A scalable system must be observable. AWS Lambda provides this by default with:

- Logging
- Metrics
- Tracing

These capabilities enable you to monitor system health, debug issues, and make informed scaling decisions. Metrics can also feed into **Auto Scaling Group (ASG)** policies.

[More on AWS Lambda](https://aws.amazon.com/lambda/?p=pm&c=la&z=4)

---

## Auto Scaling

With observability in place, the next step is implementing **Auto Scaling**—defining policies that trigger scale-out or scale-in actions. These policies can be based on:

- CPU usage
- Memory pressure
- Network traffic
- Time-based patterns (e.g., predictable peak hours)

![ASG](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/znlq1vcfkv3rwvmpopy2.png)

---

## Conclusion

Building a highly scalable and resilient application in AWS is challenging but achievable. You can start with a simple, monolithic architecture and progressively evolve it to handle millions of users.

Along the way, keep these resilience patterns in mind:

- Minimize integration points
- Prevent cascading failures
- Avoid blocked threads and slow responses
- Implement timeouts and circuit breakers
- Use bulkheads to isolate failures
- Embrace the **Fail Fast** principle: detect and handle errors early

**There has never been a better time to be an engineer and create value in society through software.**


- [LinkedIn](https://www.linkedin.com/in/%F0%9F%91%A8%E2%80%8D%F0%9F%8F%AB-jorge-tovar-71847669/)
- [Twitter](https://twitter.com/jorgetovar621)
- [GitHub](https://github.com/jorgetovar)

If you enjoyed the articles, visit my blog at [jorgetovar.dev](https://jorgetovar.dev).
