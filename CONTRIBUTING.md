# Contributing to Guardian AI Companion

We love your input! We want to make contributing to Guardian AI Companion as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the code
- Submitting a fix
- Proposing new features
- Becoming a maintainer

## Development Process

We use GitHub to host code, to track issues and feature requests, as well as accept pull requests.

## Pull Requests

Pull requests are the best way to propose changes to the codebase. We actively welcome your pull requests:

1. Fork the repo and create your branch from `main`.
2. If you've added code that should be tested, add tests.
3. If you've changed APIs, update the documentation.
4. Ensure the test suite passes.
5. Make sure your code lints.
6. Issue that pull request!

## Any contributions you make will be under the MIT Software License

In short, when you submit code changes, your submissions are understood to be under the same [MIT License](http://choosealicense.com/licenses/mit/) that covers the project. Feel free to contact the maintainers if that's a concern.

## Report bugs using GitHub's [issue tracker](https://github.com/rodolfoiron9/guardian-ai-companion/issues)

We use GitHub issues to track public bugs. Report a bug by [opening a new issue](https://github.com/rodolfoiron9/guardian-ai-companion/issues/new); it's that easy!

## Write bug reports with detail, background, and sample code

**Great Bug Reports** tend to have:

- A quick summary and/or background
- Steps to reproduce
  - Be specific!
  - Give sample code if you can
- What you expected would happen
- What actually happens
- Notes (possibly including why you think this might be happening, or stuff you tried that didn't work)

People *love* thorough bug reports. I'm not even kidding.

## Use a Consistent Coding Style

* 4 spaces for indentation rather than tabs
* You can try running `black` for style unification
* Follow PEP 8 guidelines
* Use type hints where possible
* Write docstrings for all public functions and classes

## Plugin Development Guidelines

When contributing plugins:

1. Follow the BasePlugin interface
2. Include comprehensive error handling
3. Validate all external inputs
4. Use only approved imports (see security guidelines)
5. Include unit tests
6. Document all capabilities and commands
7. Provide example usage

## Security Guidelines

* Never commit API keys or secrets
* Use environment variables for configuration
* Validate all user inputs
* Follow the principle of least privilege
* Report security vulnerabilities privately

## Testing

* Write tests for new features
* Ensure all tests pass before submitting PR
* Include both unit tests and integration tests
* Test plugin loading/unloading scenarios
* Test security validation

## Documentation

* Update README.md if needed
* Add docstrings to new functions
* Update plugin documentation
* Include usage examples

## License

By contributing, you agree that your contributions will be licensed under its MIT License.

## References

This document was adapted from the open-source contribution guidelines for [Facebook's Draft](https://github.com/facebook/draft-js/blob/a9316a723f9e918afde44dea68b5f9f39b7d9b00/CONTRIBUTING.md).