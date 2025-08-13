# Project Template

A minimal backend template for experimenting with distributed systems patterns, inspired by the Twitter timeline example from _Designing Data-Intensive Applications_ by Martin Kleppmann.

## Features

- User authentication (username & password)
- Posting messages ("tweets")
- Timeline feed using **fan-out on write**
- Asynchronous background processing for feed updates

## Tech Stack

- **Python 3.13**
- **FastAPI** (API framework)
- **PostgreSQL** (database)
- **Redis** (queue/pub-sub)
- **Docker** (containerization)

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/get-started)
- [Git](https://git-scm.com/)
- [uv](https://docs.astral.sh/uv/)

### Local Deployment

Clone the repository and start the services:

```bash
git clone https://github.com/den0xquant/python-microservice-template
cd python-microservice-template
docker compose up --build -d
```

The API will be available at [http://localhost:80/docs](http://localhost:80/docs).

## License

MIT
