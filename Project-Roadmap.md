# Metadata Management

* [Model Registry](https://docs.google.com/document/d/1uBVBc0-ejg0QceXnC_6TOQsE_pC9VoIsgZnSVQ7H6Y0) (Shipped in [0.12.13](https://docs.determined.ai/0.12.13/release-notes.html))
* Notebook Cell Persistence
* Distributed Metrics Computation
  * Test Set Metrics
  * Batch Scoring
* Profiling for Distributed Training
* “Projects”
  * Group together Experiments, TensorBoards, Notebooks, Commands & Shells
* Source Control (e.g., git) integration

# Hyperparameter Search

## HP Search Performance Enhancements

* New `searcher` method: `adaptive_asha` - A State of the Art Implementation of [Asynchronous Successive Halving (ASHA)](https://arxiv.org/abs/1810.05934) (Shipped in [0.12.13](https://docs.determined.ai/0.12.13/release-notes.html))

## HP Visualization and UX Enhancements

* Advanced Visualization Tools
* Nested Hyperparameters

## Neural Architecture Search (NAS)

* Weight-Sharing for NAS
* Resource-Constrained NAS

# Model Training

* [Native API](https://docs.determined.ai/latest/topic-guides/model-definitions/native-api.html) Improvements
* Trial Logs Improvements
* Distributed Training Improvements

## Support for Complex PyTorch Models and Workflows (Shipped in [0.12.13](https://docs.determined.ai/0.12.13/release-notes.html))

* Multiple models, optimizers, and learning rate schedulers
  * Implement [GANs](https://github.com/determined-ai/determined/tree/master/examples/official/trial/mnist_gan_pytorch) today; Reinforcement Learning & Neural Architecture Search, soon.

## Remove Steps From User Interface (Ships in 0.12.14/0.13.0)

* Rather than using "steps" (which new users to Determined are frequently confused by), user interfaces will instead use records, batches or epochs ([design doc](https://docs.google.com/document/d/1jS8V8vMC4ndqjzR4eRAWq_1WGUE_6oQO7PTPlqO8Qso))

## PyTorch Lightning API Support

# Resource Management

* Support for Kubernetes
* Heterogeneous Instance Types for Dynamic Agents
  * Resource Pools comprised of different instance types to optimize price-performance
  * Support for Spot Instances on AWS
* Priority Scheduling with Preemption
* Training Accelerator Diversity (e.g., TPU)
* Dynamic Agents on Azure

# System Integrations

* REST API
  * Declarative, Documented, Interactive
  * Swagger API Spec & UI
* gRPC API
  * Go & Python bindings and SDKs
  * CLI rewrite in Go
* Workflow Engines (DAG Schedulers)
  * e.g., Apache Airflow, Argo Workflows
* 3rd Party Model Serving
  * e.g., Seldon, Algorithmia
* 3rd Party Data Management
  * e.g., Pachyderm, DVC

# System Administration

* Observability
  * System Logs
  * System Metrics
  * System Alerts
* Cluster & Accelerator Utilization (i.e., not just Allocation)
* Live-update of Master configuration