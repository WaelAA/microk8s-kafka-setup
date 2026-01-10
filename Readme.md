# MicroK8s Kafka Project (Strimzi Operator)

This project automates the deployment of a Kafka cluster on MicroK8s using the Operator Lifecycle Manager (OLM).

## 🚀 Deployment Order

1. **Create the Namespace**: Establish the `kafka-project` environment.

```bash
   microk8s kubectl apply -f 01-namespace.yaml
```

2. **Install the Operator**: Subscribe to the Strimzi Operator via OLM.

```bash
microk8s kubectl apply -f 02-subscription.yaml
```

*Note: Wait for the `strimzi-cluster-operator` pod to reach 'Running' status.*

3. **Deploy Kafka**: Create the 3-node Kafka and Zookeeper cluster.

```bash
microk8s kubectl apply -f 03-kafka-cluster.yaml
```

4. **Create a Topic**: Initialize the `testing-topic` for data.

```bash
microk8s kubectl apply -f 04-topic.yaml
```

## 🔍 Monitoring & Logs

* **Check Pod Status**: `microk8s kubectl get pods -n kafka-project`
* **Watch the Operator's Mind**: `microk8s kubectl logs -f -l name=strimzi-cluster-operator -n kafka-project`
* **Verify the Topic**: `microk8s kubectl get kafkatopic -n kafka-project`

## 🧹 Cleanup

To remove all resources, run:
`microk8s kubectl delete -f .`

---

### 🧪 Verification

When you run that last command to check the topic (`microk8s kubectl get kafkatopic -n kafka-project`), the output will show you if the **Topic Operator** (the Librarian) was successful.

**If the operator encountered no issues and successfully created the topic inside the Kafka brokers, what do you think the value in the `READY` column will be for your `testing-topic`?**

