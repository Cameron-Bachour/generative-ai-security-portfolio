# Cloud & Infrastructure Security

[Back to portfolio](../../README.md)

## Objective

Configure a Python application to use Google Cloud Vertex AI, then examine infrastructure controls and system behavior in separate Generative AI Security coursework. The Lab 7 exercises covered cloud networking, infrastructure as code, containerization, orchestration, and host and web security analysis.

## Implemented and tested in coursework

I configured a LangChain agent to call Gemini through Vertex AI, using environment settings for the model, project, and region and Application Default Credentials for local development. I verified that the agent could invoke a local tool in the academic environment.

```mermaid
flowchart LR
    A["Local Python agent"] --> B["Model, project, and region settings"]
    A --> C["Application Default Credentials"]
    B --> D["Gemini on Vertex AI"]
    C --> D
    A --> E["Local text-analysis tool"]
```

The diagram represents the agent integration. The source and setup documentation for that project were available for portfolio review.

## Lab 7 configuration exercises

These activities are based on my account of the coursework I completed. The original repository does not contain the Lab 7 configurations or test records. The exercises are described individually because they do not establish a single integrated deployment.

| Area | What I worked on |
| --- | --- |
| Google Cloud virtual machines and firewall rules | Created virtual machines in Google Cloud and configured cloud firewall rules. |
| Stateful Linux filtering | Worked with `iptables` rules that account for connection state. |
| Terraform | Wrote configurations for virtual machines and static IP addresses. |
| Docker | Worked with multi-stage Dockerfiles for Python applications, separating build steps from the runtime stage. |
| Kubernetes | Worked with ReplicationControllers and Services of type `LoadBalancer`, covering replica management and service exposure. |

## Lab 7 analysis tasks

| Area | What I examined |
| --- | --- |
| NGINX and HTTPS | Reviewed NGINX configuration for HTTPS, TLS certificate settings, and HTTP-to-HTTPS redirects. |
| Linux processes and listening services | Inspected running processes, identified their executables, and examined listening network services. Enumerated process environment variable names without disclosing secret values. |
| Certificate transparency | Used `jq` to query and review certificate transparency records in JSON. |

## Security considerations and lessons

Cloud firewall rules, host filtering, and listening services each answer a different question about network exposure. Reviewing them together helps explain why an application may be reachable from one location and inaccessible from another. NGINX configuration review connects that network view to the certificate settings and redirect behavior a web client encounters. Process inspection also illustrates how to document runtime configuration while minimizing disclosure of sensitive environment information.

The Vertex AI tool invocation is the verified implementation result described here. The Lab 7 activities demonstrate academic configuration and analysis practice. Runtime outcomes such as firewall enforcement, load balancer reachability, and redirect behavior remain unverified for this write-up.

## Proposed validation

For a future reproducible lab, record expected and observed outcomes for allowed and blocked connections, verify service reachability from an approved test client, and check HTTPS and redirects independently. Keep the topology and test data synthetic when publishing evidence.
