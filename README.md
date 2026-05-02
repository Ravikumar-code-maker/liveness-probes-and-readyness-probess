# liveness-probes-and-readyness-probess
n Kubernetes, liveness and readiness probes are health checks used by the kubelet to manage container lifecycle and traffic routing.

A liveness probe is used to determine whether a container is still running correctly. If the liveness probe fails, Kubernetes assumes the application is in a bad state (such as a deadlock or unresponsive condition) and restarts the container automatically. This helps in self-healing of applications.

A readiness probe, on the other hand, is used to determine whether the application is ready to accept user traffic. If the readiness probe fails, Kubernetes removes the pod from the Service endpoints, meaning it will not receive any traffic, but the container is not restarted. Once the probe passes again, the pod is added back and starts receiving traffic.

In simple terms, liveness ensures the application is alive, while readiness ensures the application is ready to serve requests.
