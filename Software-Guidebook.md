# Context
The SDC Competition Platform provides an infrastructure to develop and assess testing tools for self-driving cars (SDCs).
Furthermore, it collects and provides the tools built by the participants of several competition editions.

# Functional Overview
The Competition Platform provides the following functionalities:
- Interfaces for testing tools
- Reference implementations of several testing approaches
- Evaluation metrics and tools to assess testing approaches

# Quality Attributes
- Extensibility
- Flexibility
- Usability

# Constraints
- Time, budget, and resources
- Approved technology lists and technology constraints
- Target deployment platform
- Local standards
- Public standards
- Standard protocols
- Standard message formats
- Size of the software development team
- Skill profile of the software development team
- Nature of the software being built

# Principles
- Use Docker
- Language agnostic (gRPC)
- Clearly define interfaces according to the competition
- Every decision should consider the evaluation of the tools
- KISS (Keep It Simple Stupid)

# Software Architecture
- The tools are gRPC services providing interfaces
- The evaluators are gRPC clients, which use the interfaces of the services

```mermaid
block-beta
  columns 3
  d("Evaluator (Docker Container)"):1
  blockArrowId5<["gRPC"]>(x)
  g("ToolX (Docker Container)"):1
  block:group3:3
    docker("Docker with Nvidia Runtime")
  end

```
# Code
## gRPC and Protocol Buffers
The platform uses the [gRPC](https://grpc.io/) communication framework.
With this technology, the competition platform provides the participants technological flexibility.
The participants can use for their implementation a wide range of supported programming languages.

For each edition of the competition, we define a specific interface for gRPC with Protocol Buffers.
The interface will be implemented by the competition participants, which are service in the gRPC context whereas the evaluation tool is the client. 

### Services

### Clients


# Data
# Infrastructure Architecture
# Deployment
# Operation and Support
# Development Environment
# Decision Log
