# Technologies

This page explains our technology choices and their benefits for the Internal Source Extract service.

## Core Technologies

### Python & FastAPI

#### Why Python?
Python excels in handling data processing tasks, and its vast ecosystem offers numerous libraries for connecting to various data sources, such as:

* Databases
* APIs
* Data manipulation
* Clouds

#### Type Hinting
Python's support for type hinting improves code clarity and maintainability. FastAPI builds on this feature by using type hints for:

* Automatic request validation
* Documentation generation

This ensures our code is robust and easy to debug, reducing potential errors early in development.

#### Great Documentation
FastAPI is renowned for its excellent documentation, which:

* Provides clear and concise examples
* Covers a wide range of use cases
* Simplifies onboarding for new developers

Python's own extensive documentation further supports developers in mastering the language and its libraries.

#### Widely Used in the Global Project
The choice of Python with FastAPI aligns with the technology stack used by other teams in our global project.

This brings the following advantages:

* Easier knowledge sharing
* Consistency in tools and practices
* Simplified integration of microservices across teams

This alignment ensures smoother collaboration and compatibility within the larger ecosystem.

#### Scalability and Performance
FastAPI is built on top of Starlette and Pydantic, making it:

* Highly performant due to asynchronous support
* Scalable for handling high-concurrency applications

This makes it a future-proof choice for our growing project requirements.

## Key Dependencies

### Web Framework Stack
- **FastAPI**: Modern, fast web framework for building APIs
- **Uvicorn**: Lightning-fast ASGI server implementation
- **Pydantic**: Data validation using Python type annotations
- **Pydantic-Settings**: Settings management with Pydantic models

### Development & Testing
- **Pytest**: Testing framework
- **Pytest-cov**: Test coverage reporting
- **Pytest-asyncio**: Async test support
- **HTTPX**: Modern HTTP client for testing

### Environment & Configuration
- **Python-dotenv**: Environment variable management
- **Requests**: HTTP library for API calls

## Infrastructure

### Docker
Our application is containerized using Docker, providing:
- Consistent development environments
- Easy deployment
- Isolated runtime environment
- Simple dependency management

### Development Tools
- **Pipenv**: Dependency and virtual environment management
- **Coverage.py**: Code coverage measurement

## PDF Processing

### XPdfReader
We use the command-line tool **XpdfReader** for PDF processing because:

- It's the only tool identified that can extract table information line by line
- Provides precise table extraction capabilities
- Integrates well with our Python workflow through subprocess calls

Key advantages:
- Accurate table structure parsing
- Detailed granularity in data extraction
- Reliable PDF parsing capabilities

## System Requirements

### Runtime
- Python 3.13
- Docker
- XPdfReader
- System dependencies:
  - gcc
  - libpq-dev
  - build-essential
  - poppler-utils

### Development
- Git for version control
- Docker and Docker Compose
- Python development tools

## References & Documentation

### Core Technologies
- Python
  - [Python Official Documentation](https://docs.python.org/3.13/)
  - [Python Package Index (PyPI)](https://pypi.org/)
  - [Python Type Hints Documentation](https://docs.python.org/3/library/typing.html)

- FastAPI
  - [FastAPI Official Documentation](https://fastapi.tiangolo.com/)
  - [FastAPI GitHub Repository](https://github.com/tiangolo/fastapi)
  - [Starlette Documentation](https://www.starlette.io/) (FastAPI's foundation)

### Key Dependencies
- Web Framework
  - [Uvicorn Documentation](https://www.uvicorn.org/)
  - [Pydantic Documentation](https://docs.pydantic.dev/)
  - [Pydantic-Settings Documentation](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)

- Testing
  - [Pytest Documentation](https://docs.pytest.org/)
  - [Pytest-cov Documentation](https://pytest-cov.readthedocs.io/)
  - [Pytest-asyncio Documentation](https://pytest-asyncio.readthedocs.io/)
  - [HTTPX Documentation](https://www.python-httpx.org/)

- Environment & Configuration
  - [Python-dotenv Documentation](https://github.com/theskumar/python-dotenv)
  - [Requests Documentation](https://requests.readthedocs.io/)

### Infrastructure
- Docker
  - [Docker Documentation](https://docs.docker.com/)
  - [Docker Compose Documentation](https://docs.docker.com/compose/)

- Development Tools
  - [Pipenv Documentation](https://pipenv.pypa.io/)
  - [Coverage.py Documentation](https://coverage.readthedocs.io/)

### PDF Processing
- XPdfReader
  - [XPdf Official Website](https://www.xpdfreader.com/)
  - [XPdf Tools Documentation](https://www.xpdfreader.com/pdftotext-man.html)

### System Dependencies
- [GCC Documentation](https://gcc.gnu.org/onlinedocs/)
- [Poppler Utils Documentation](https://poppler.freedesktop.org/)

### Best Practices & Style Guides
- [Python PEP 8 Style Guide](https://peps.python.org/pep-0008/)
- [FastAPI Best Practices](https://fastapi.tiangolo.com/advanced/best-practices/)
- [Docker Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)