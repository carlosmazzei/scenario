# Contribution guidelines

Contributing to this project should be as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the code
- Submitting a fix
- Proposing new features

## Github is used for everything

Github is used to host code, to track issues and feature requests, as well as accept pull requests.

Pull requests are the best way to propose changes to the codebase.

1. Fork the repo and create your branch from `main`.
2. If you've changed something, update the documentation.
3. Make sure your code lints (using `scripts/lint`).
4. Test your contribution (`pytest`).
5. Add an entry to the [changelog](CHANGELOG.md).
6. Issue that pull request!

## Any contributions you make will be under the MIT Software License

In short, when you submit code changes, your submissions are understood to be under the same [MIT License](http://choosealicense.com/licenses/mit/) that covers the project. Feel free to contact the maintainers if that's a concern.

## Report bugs using Github's [issues](../../issues)

GitHub issues are used to track public bugs.
Report a bug by [opening a new issue](../../issues/new/choose); it's that easy!

## Write bug reports with detail, background, and sample code

**Great Bug Reports** tend to have:

- A quick summary and/or background
- Steps to reproduce
  - Be specific!
  - Give sample code if you can.
- What you expected would happen
- What actually happens
- Notes (possibly including why you think this might be happening, or stuff you tried that didn't work)

People *love* thorough bug reports. I'm not even kidding.

## Use a Consistent Coding Style

Use [Ruff](https://github.com/astral-sh/ruff) to lint and format the code; `scripts/lint` runs both.

## Test your code modification

This custom component is based on [integration_blueprint template](https://github.com/ludeeus/integration_blueprint).

It comes with development environment in a container, easy to launch
if you use Visual Studio Code. With this container you will have a stand alone
Home Assistant instance running and already configured with the included
[`configuration.yaml`](./config/configuration.yaml)
file.

## Releasing

1. Update `version` and the `pyscenario` requirement in `custom_components/scenario/manifest.json`.
2. If the requirement changed, update `requirements.in` and regenerate both lock files with Python 3.14:

    ```shell
    pip-compile --allow-unsafe --generate-hashes --strip-extras --output-file=requirements.txt requirements.in
    pip-compile --allow-unsafe --generate-hashes --strip-extras --output-file=requirements.test.txt requirements.test.in
    ```

3. Move the changes into a new version section in [`CHANGELOG.md`](CHANGELOG.md) and merge into `main`.
4. Publish a GitHub release tagged `vX.Y.Z` targeting `main`. This step is manual; publishing triggers the workflow that attaches `scenario.zip` to the release.

## License

By contributing, you agree that your contributions will be licensed under its MIT License.
