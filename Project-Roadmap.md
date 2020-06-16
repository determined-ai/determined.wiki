Current Project Roadmap
=======================

# Metadata Management

* [Model Registry](https://docs.google.com/document/d/1uBVBc0-ejg0QceXnC_6TOQsE_pC9VoIsgZnSVQ7H6Y0)

# Hyperparameter Search

## HP Performance Enhancements

## Graceful Trial Termination

* Fault tolerance for persistent trial errors (e.g., GPU OOM errors)
* Allow users to stop a subset of trials
* Support Early Stopping Framework Callbacks (e.g., [tf.keras.callbacks.EarlyStopping](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/EarlyStopping))

# Model Training

## Distributed Training Performance

## Remove Steps From User Interface

* Rather than using "steps" (which new users to Determined are frequently confused by), user interfaces will instead use batches or epochs ([design doc](https://docs.google.com/document/d/1jS8V8vMC4ndqjzR4eRAWq_1WGUE_6oQO7PTPlqO8Qso))

## Support for Complex PyTorch Models

* Multiple optimizers, models, and learning rate schedulers

## PyTorch Lightning API Support

## Support for Complex Training Workflows

* GANs, RL, Weight-Sharing NAS

## Support for Computing Test Set Metrics

# Resource Management

## Support for Kubernetes

# Misc

## Public REST API

## Improved Notebook Fault Tolerance