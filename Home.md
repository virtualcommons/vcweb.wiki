# Overview
vcweb is a Django framework for developing collective action research experiments. It provides data models and
abstractions for configuring, collecting and managing experiment data and offers complete flexibility over user
interface implementation to the experiment designer. 

### Current efforts

Areas of active development include:

- documenting the entire framework
- storing and managing graph data representing social network relationships that can affect information flow
- improving the data value API (participant and group data, experiment and round parameterizations)
- Django Rest Framework integration
- add django channels support (consider replacing sockjs-tornado)

### Running experiments
Please visit our [Features](Features) page for a detailed listing and screenshots of vcweb features.

If you would like experimenter access to run trial experiments, please [contact us](https://vcweb.asu.edu/contact). 

### Experiments in production

* Lighter Footprints
* Forestry
* Boundary Effects

### Experiments in development

* Forestry treatment for Daniel DeCaro
* Irrigation

## Technology stack

* [Python 2.7 or later](http://python.org)
* [PostgreSQL](http://www.postgresql.org)
* [Django 1.9](http://www.djangoproject.com)
* [Fabric](http://www.fabfile.org) for build management & deployment
* [sockjs](https://github.com/sockjs/) and [sockjs-tornado](https://github.com/MrJoes/sockjs-tornado/) and [Redis](https://redis.io) for server push


See [our developer docs](Developer Documentation) for more details on local development setup.
