## RECAST Frontend
- perimeter institute http://recast.perimeterinstitute.ca/
- new prototype http://recast-frontend.herokuapp.com/

### repositories
- https://github.com/recast-hep/recast-frontend (current site, Drupal based)
- https://github.com/lukasheinrich/recast-newfrontend (possible start for new site, Flask + Celery + Postgres + Cern SSO)
- https://github.com/recast-hep/recast-database ( Flask-SQLAlchemy object-relational mapping / models for new frontend)
## CAP
- https://pseudo-cap.herokuapp.com/

### repositories
- https://github.com/lukasheinrich/pseudo-cap (pseudo CAP implementation with REST-like API to get JSON data)
- https://github.com/cernanalysispreservation (main CAP GitHub project)

## Docker Registry
- currently normal docker.io registry
- CERN internal registry

## Worker Node

### Components
- supervisord
- diamond
- statsd
- celery worker
- RECAST backend
- RECAST plugin
- Docker
- extra resources
  - CVMFS
  - AFS
  - recast_auth


### Repositories
- https://github.com/recast-hep/recast-backend
- https://github.com/recast-hep/recast-cloudutils (OpenStack provisioning scripts)

## RECAST plugins (Celery Entry Point)

- https://github.com/recast-hep/recast-cap-demo
- https://github.com/recast-hep/recast-dilepton-demo
- https://github.com/recast-hep/recast-docker-demo
- https://github.com/recast-hep/recast-rivet-recaster-demo
- https://github.com/recast-hep/recast-dmhiggs-demo
- https://github.com/recast-hep/recast-fullchain-demo
- https://github.com/recast-hep/recast-helloworld-demo
- https://github.com/recast-hep/recast-hype-demo
- https://github.com/recast-hep/recast-susyhiggs-demo

## Workflow Execution (Adage)

- multiple backends (multiprocessing / Celery? / IPython parallel?)

### Repositories
- https://github.com/lukasheinrich/adage

## Monitoring
- Grafana
- currently runs on http://testing-headnode.cern.ch:80

### Repositories
- https://github.com/kamon-io/docker-grafana-graphite (GitHub)
- https://hub.docker.com/r/kamon/grafana_graphite/ (Docker Image)

## Control Center
- core control center
- result blueprints

### Repositories
- https://github.com/recast-hep/recast-control-center-prototype
- https://github.com/recast-hep/recast-resultblueprints

## Redis Broker / Job Store
- just vanilla redis store hosted on recast-demo.cern.ch

## Misc
- docker swarm/compose experiment
  - docker-compose setup to run adage with celery backend
- recast cli app
  - cli to interact with frontend (add requests, list requests, etc)
  - https://github.com/recast-hep/recast-cli
- RECAST python API
  - python wrapper for REST API of frontend
  - https://github.com/recast-hep/recast-api
- RECAST requests via pull-requests and GitHub Webhooks
  - https://github.com/recast-hep/recast-github-webhooks
- Selenium testing 
  - https://github.com/recast-hep/recast-frontend-testing
- Developer Kit
  - help develop new recast plugins locally (i.e. celery entry points) 
  - https://github.com/recast-hep/recast-devkit
