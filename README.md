# ThingWorx IoT Stream Practice

A comprehensive guide to implementing and managing ThingWorx IoT Streams for enterprise IoT applications.

## Overview

This documentation provides practical guidance for leveraging ThingWorx IoT Streams to:
- Export data from ThingWorx to external systems
- Implement durable queues for reliability
- Design scalable streaming architectures
- Integrate with Kafka and Azure Event Hub

## Key Features

- **External Routing**: Stream property updates, events, and custom payloads to external consumers
- **Durable Queues**: Persist internal queues to external brokers for restart protection
- **Scalable Architecture**: Design patterns for high-throughput and high-availability scenarios
- **Practical Examples**: Working code samples and deployment configurations

## Target Audience

This guide is designed for:
- ThingWorx developers implementing data export scenarios
- Platform architects designing IoT streaming solutions
- DevOps engineers deploying and managing IoT Stream infrastructure
- System integrators connecting ThingWorx with enterprise systems

## Prerequisites

- ThingWorx 10.0+ with IoT Streams capability
- Basic understanding of ThingWorx entities and services
- Familiarity with message queuing concepts (Kafka/Azure Event Hub)
- Development environment with appropriate access permissions

## Getting Started

1. **Core Concepts**: Start with terminology and fundamental concepts
2. **Configuration**: Learn to set up Queue Providers and IoT Streams
3. **Implementation**: Follow practical examples and use cases
4. **Scaling**: Apply architectural patterns for production deployments

## Documentation Structure

This guide is organized into focused chapters covering:
- Core terminology and concepts
- Queue provider configuration
- IoT Stream entity setup
- External routing patterns
- Durable queue implementation
- Scaling considerations
- Troubleshooting and monitoring

## Support and Resources

- **Author**: Xu Desheng (dxu@ptc.com)
- **Technical Review**: Rosu, Vladimir (vrosu@ptc.com)
- **Software Version**: ThingWorx 10.0.1
- **Documentation Version**: 1.1.0
- **Last Updated**: 2025-09-30

For questions, feedback, or additional support, please contact the authors or refer to the official ThingWorx documentation.


## Changelog

### [v1.1.0] - 2025-10-02

- accept review comment from Vladimil
- enable github publish PTCInc/iot_stream

### [v1.0.0] - 2025-09-30

- release due to dead line
- disabled github publish since it's not approved yet.

### [v0.1.0] - 2025-09-24
- Add README-first.pdf
- Intialized the publish process from internal gitlab to public github repo.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
