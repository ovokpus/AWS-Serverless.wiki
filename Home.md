# Welcome to the aws-serverless wiki!

---

## Installing the required tools

AWS SAM CLI depends on a set of underlying tools which will be explained below, but whose full setup instructions are out of the scope of this course. That kind of information is easy to find online once you know what to look for, and it is likely to be updated more frequently directly on the individual tool websites. If you experience any problems with installing the tools below or want to use an alternative way of managing the packages, check out the [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/index.html) online.

### Python
The SAM command-line tools are actually a set of Python scripts so you will need the Python runtime installed on your machine. You can use Python 2 version 2.7 or later, or Python 3 version 3.6 or later. Most Linux and macOS machines already have some version of Python installed. If you are unsure about this, check whether Python is installed and which version you have by running the following command:

```bash
python --version
```

If this command prints an error or you are using an outdated version, you will need to upgrade Python. In case you need to upgrade or install Python, get the one-click installer from https://www.python.org/.

### PIP

In addition to the Python runtime, you will also need to have the pip package management tool. Most Python installations already have one. To check whether it is installed on your machine, run the following command:

```bash
pip --version
```

If this command prints an error, pip is missing on your system, so install it using the instructions from https://pip.pypa.io/.

### AWS CLI
The final prerequisite is the basic AWS command-line tools package. Most developers that access AWS in any way usually have those tools already installed. To check whether your system already has these tools, run the following command:

```bash
aws --version
```

If the command prints an error, you can download the tools by running the following command:

```bash
pip install awscli
```

Alternatively, get a ZIP or a binary installer for your operating system from the [AWS CLI documentation site](https://docs.aws.amazon.com/cli/).

### Installing on macOS

In order for Python to work on macOS, you will also need to set up basic development command-line tools. You can install them by running the following command:

```bash
xcode-select --install
```

If you installed Python using brew, make sure it’s version 2.7 or later. Older versions will not work well with SAM.

### Docker
SAM tools use Docker, a container management system, to simulate the Lambda execution environment for local testing and debugging. You don’t need to install the full Docker service; the free (community) Docker Desktop tools are enough for all development tasks, including working with all the examples in this course. If you do not have Docker Desktop tools already installed, get the one-click installer for your operating system directly at [the Docker website](https://www.docker.com/products/docker-desktop). You will not need Docker to actually run the code in production.

