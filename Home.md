###  Code Pattern
# Deploy an application to Openshift 4 using Redhat's universal base image

By Grant Steinfeld <grant.steinfeld@ibm.com>

[get the code](https://github.com/IBM/python-ubi-openshift)

### Summary
This code pattern is part of the Bee Travels project that focuses on deploying a Python currency exchange application to Openshift 4 using Redhat's universal base image

### Technologies

* Python
* Flask
* RedHat Universal Base Image (UBI)
* OpenShift 4
* Microservices


### Description

> Red Hat Universal Base Images (UBI) are OCI-compliant container base operating system images with complementary runtime languages and packages that are freely redistributable. Like previous RHEL base images, they are built from portions of Red Hat Enterprise Linux

> This code pattern will show you how to create a world class currency conversion microservice using Test Driven Development (TDD) in Python.  This code pattern is a microservice that is a part of the [Bee Travels project](https://github.com/bee-travels-python)

### When you have completed this code pattern, you will understand how to:

* Design and create a Python microservice with a REST interface that has a swagger test harness where you can manually inspect, discover, and run the various API endpoints.
* Use and run this simple microservice.
* Build a docker image of this microservice using the RedHat Universal Base Image(UBI)
* Deploy and run this microservice on OpenShift version 4



## Architecture

This is the flow of the currency conversion microservice.

![architecture flow diagram](https://github.com/IBM/python-ubi-openshift/blob/development/doc/images/architecture.jpg)

***figure 1: Architecture flow***

1. Client API Consumer calls the microservice over the internet (http/s request).
1. Flask process acts as a `web server` and accepts the REST request (e.g. GET /convertCurrency/ZAR/USD/600.66).
1. Code routing in Flask passes the request to a service module which in turn calls the External European Currency Exchange API (http://api.exchangeratesapi.io).
1. An exchange rate for ZAR is retrieved and stored. The value of 600.66 South African Rands (ZAR) is converted to US Dollars(USD).
1. Flask then sends a response to the calling consumer with the dollar amount (in this case, $40.59 ).


# Steps to run this code pattern

1. Clone the repo by running `git clone https://github.com/IBM/python-ubi-openshift.git`
1. Install packages with `Pipenv`
1. Start the Flask microservice in it's Python Virtual Environment, by running `python src/main.py`
1. Browse the API from your browser `localhost:7878`

### Runtimes

* Python3 / Flask

### Related Links

[Introducing the Red Hat Universal Base Image ](https://www.redhat.com/en/blog/introducing-red-hat-universal-base-image) - blog by Scott McCarty

[Python Testing with pytest: Simple, Rapid, Effective, and Scalable.](https://pragprog.com/book/bopytest/python-testing-with-pytest) Okken, Brian. Pragmatic Bookshelf.

[docs on flask-restplus](https://pypi.org/project/flask-restplus/)

