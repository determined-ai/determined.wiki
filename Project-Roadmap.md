# Determined Roadmap (by User Persona)

## Machine Learning Engineer

### Short-Term (Next 3 months)

* **HP Search Visualizations**

  * Additional visualizations that allow users to better understand how changing hyperparameter values impact the downstream validation task of interest. With this information, users gain a more intuitive understanding of the models they are training and can use this to build a useful prior for future experiments. In particular, visualizations can aid users to better understand questions like:

    * Which hyperparameters are important for my problem?

    * Which optimizer should I use? How should I scale the learning rate with batch size for my model?

    * Do larger or smaller models perform better? Is the model of sufficient complexity for the problem? 

    * Is generalization an issue for my model?  If so, what regularization methods (e.g., weight-decay, drop-out, smaller batch size, larger learning rate, etc) correlate with improved performance?

* **Neural Architecture Search**

  * Neural Architecture Search (NAS) has emerged as a promising solution to automating the discovery of more efficient architectures for applications of interest. NAS has made a significant impact in computer vision where the latest state-of-the-art models for image classification and object detection in the mobile setting have been discovered by NAS methods (cf. OFA, EfficientDet). While exciting, it is still difficult for practitioners to apply NAS to their problems due to the lack of tooling and steep learning curve.

  * HP Search Constraints

    * Allow users to specify constraints for HP settings (e.g., only train models of a specific size or latency, exclude HP settings with specific values for certain HPs, etc.,).

  * NAS via Adaptive HP Search

    * Allow users to run Adaptive HP search with specific constraints over common NAS search spaces. This will provide a practical NAS solution to help users find architectures for specific deployment scenarios.

  * NAS Search Spaces
    * DARTS CNN and RNN
    * MobileNetV3 search space used for EfficientNet and MNASNet

* **Trial Logs Improvements**



* **Model Hub**: Advanced training workflows with popular model libraries (e.g., HuggingFace and MMDetection), simplified

  * Few machine learning researchers and engineers implement their own model architectures from scratch. Instead, they fine-tune and adapt existing trained models for their task. Consequently, collections of model implementations like HuggingFace have become an integral part of ML engineering workflows and command large user bases. HuggingFace’s Transformer library of NLP models has 36K stars on Github while MMDetection’s collection of object detection models has 12K.

  * While libraries like HuggingFace provide a great set of models out of the box, they lack adequate support, nor have a consistent and easy UX, for workflows that require scaling training beyond one GPU, managing cloud resources, or experiment tracking.

  * Offer users a tightly integrated platform that addresses these challenges and limitations by using Determined as a harness to drive their training workflows with these libraries. Model Hub will feature new library-specific Trial APIs to improve the user experience of training models from external libraries with Determined, and will be upstreamed to the HuggingFace and MMDetection GitHub repos and showcase results obtained using popular model architectures on popular tasks.

* **PythonTrial**: Expand support beyond DL to Python-based ML Frameworks

  * Support training models with Machine Learning frameworks such as XGBoost, spaCy, Ray, Dask, etc.,

  * Users can use a _single_ Metrics Tracking pane across all of their Deep Learning (DL) and Machine Learning (ML) training initiatives, take advantage of Determined's simple, cost-effective and flexible (on-prem/cloud) resource management, and other advanced features such as HP Search and Model Registry.

* **Local Training Mode**: A lightweight way to get started, with reduced Time-to-Value

  * A lightweight (<5 minutes to get up and running), `pip install`-based pythonic UX appropriate for lone laptop/workstation users with support for (single-node) multi-GPU training!

  * No dependencies on Docker (incl. nvidia-docker), PostgreSQL, or managing long-running services such as the Master and Agent(s).

  * Reduce the latency to port code over to the Trial APIs, and help users build confidence that once their model trains well on their laptop/workstation (esp. in a single-node multi-GPU setting) that it will run well when submitted to a large cluster, which can be realized by simply setting/switching an environment variable (`DET_MASTER`).

#### Misc

* Custom Reducers for PyTorch
* PyTorch 1.7 
* TensorFlow 2.4

### Mid-Term (3-6 Months)

### Long-Term (6+ Months)

### Shipped (New and Noteworthy)

* Multiple Distributed Training jobs on a single Agent
* TF Keras Stateful Callbacks and Subclassing


## Platform Engineer

### Near-Term (Next 3 Months)

#### Heterogeneous Instance Types

####  Python REST API SDK

####  Priority Scheduling with Preemption

### Mid-Term (3-6 Months)

### Long-Term (6+ Months)

### Shipped (New and Noteworthy)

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