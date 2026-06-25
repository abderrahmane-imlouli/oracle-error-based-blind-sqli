# Oracle Error-Based Blind SQL Injection Demo

An educational Python project demonstrating **Error-Based Blind SQL Injection** techniques against Oracle database systems in authorized laboratory environments.

> **Disclaimer:** This repository is intended solely for educational purposes and security training. It should only be used in environments where you have explicit permission to perform testing.

## Overview

This project illustrates how conditional SQL expressions and server-side errors can be leveraged to infer hidden information from an Oracle-backed application.

Instead of relying on response delays, the script observes differences in HTTP responses caused by intentionally triggered database errors. It automates the extraction process in a controlled and repeatable manner for learning purposes.

## Features

* Demonstrates Oracle-specific error-based blind SQL injection concepts
* Character-by-character extraction workflow
* Automatic verification of expected application behavior
* Password length detection routine
* Modular Python implementation using the `requests` library
* Easy-to-configure parameters for laboratory exercises

## Requirements

* Python 3.x
* `requests`

Install dependencies:

```bash
pip install requests
```

## Configuration

Before execution, configure the target laboratory environment and update the required placeholder values such as:

* Target URL
* Session cookie
* Tracking identifier

No real credentials or production targets are included in this repository.

## Usage

Run the script after configuring the required parameters:

```bash
python main.py
```

## Learning Objectives

This project can help learners understand:

* Blind SQL Injection fundamentals
* Oracle-specific SQL behavior
* Conditional query evaluation
* HTTP response analysis
* Python automation for security testing
* Web application security concepts

## Disclaimer

This code is provided exclusively for educational use in authorized penetration testing labs, security courses, and personal practice environments.

Unauthorized use against systems without permission may violate applicable laws and policies.

## License

Released under the MIT License — see the [LICENSE](LICENSE) file for details.
