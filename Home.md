# Short Name

Create a podcast downloader using OpenWhisk

# Short Description

The Journey helps Developers to get basic ideas of Apache serverless platform OpenWhisk, IBM Bluemix Object storage and use them to build distributed microservices apps.

# Offering Type

Cloud

# Introduction

Apache OpenWhisk is a serverless, open source cloud platform that executes functions in response to events at any scale.  Our podcast downloader gets users started with IBM Cloud's implementation of OpenWhisk: Cloud Functions.

# Author

By David Liu

# Code

https://github.com/IBM/PodcastDownloader

# Video

* https://www.youtube.com/watch?v=95hDtAAzNnw

# Overview

The Journey helps Developers to get basic ideas of Apache serverless platform OpenWhisk, IBM Bluemix Object storage and use them to build distributed microservices apps, this journey utilized well known web frameworks, OpenWhisk and IBM bluemix object storage.

When the reader has completed this journey, they will understand how to:

* basic ideas of Apache serverless platform OpenWhisk
* build distributed microservices apps
* utilize IBM Cloud Object Storage service

# Flow

![](https://github.com/IBM/PodcastDownloader/blob/master/pics/architecture.png)

1. A local python app with MySQL backend is set up.
2. User packages Python Actions with a virtual environment in a zip file and uploads to IBM Cloud Functions.
3. User interacts with local app to invoke Action.
4. Data is stored in Object Storage OpenStack Swift.

# Included components

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/object-storage): Build and deliver cost effective apps and services with high reliability and fast speed to market in an unstructured cloud data store.
* [OpenWhisk](https://console.ng.bluemix.net/openwhisk): Execute code on demand in a highly scalable, serverless environment.

# Featured technologies

* [Microservices](https://www.ibm.com/developerworks/community/blogs/5things/entry/5_things_to_know_about_microservices?lang=en): Collection of fine-grained, loosely coupled services using a lightweight protocol to provide building blocks in modern application composition in the cloud.

# Blog

## Invoked my first OpenWhisk action

## Olaph Wagoner

## http://developer.ibm.com/code/?p=28433&preview=1&_ppp=415303d407

# Links

* [OpenWhisk](https://openwhisk.apache.org/): Apache OpenWhisk is a serverless event-based programming service and an Apache Incubator project.
* [OpenStack Swift](https://wiki.openstack.org/wiki/Swift): Swift is a widely-used and popular object storage system provided under the Apache 2 open source license.
* [Using IBM Object Storage in Bluemix, with Python](https://developer.ibm.com/recipes/tutorials/using-ibm-object-storage-in-bluemix-with-python/): Learn the components you will need to use IBM Object storage and Python
* [IBM Delves into Serverless Function Orchestration with the Open Source Composer Tool](https://thenewstack.io/ibm-composer-provides-way-orchestrate-multiple-serverless-functions/): Article about new software released by IBM Research
* [Automatically scale to handle peaks in banking transaction demand ](https://developer.ibm.com/code/patterns/automatically-scale-to-handle-peaks-in-banking-transaction-demand/): Another Code Pattern that utilizes Cloud Functions and Object Storage