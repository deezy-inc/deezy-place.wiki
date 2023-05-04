# NOSFT QA

Test Plan Document
Project Name: NOSFT
Date: May 4, 2023
Version: 1.0
Prepared By: @andredevjs

## Intro

This test plan document outlines the testing strategy and approach for the Nosft wallet website. The purpose of this document is to define the testing objectives, scope, schedule, and deliverables. This document will be used by the testing team and stakeholders to guide the testing process.

## Objectives and Scope

The objective of this testing is to ensure that the website release for the Nosft wallet meets all functional and non-functional requirements. The scope of the testing will cover the following areas:

* Functional testing
* Performance testing
* Security testing
* Usability testing

## Testing Approach

The testing approach for this release will involve both manual and automated testing*. The manual testing will be carried out by our team, while the automated testing will be performed using suitable tools and scripts.

## Test Environment

The following test environment will be used for the testing:

Operating System: macOS
Browsers: Google Chrome
Test tools: TBD

## Test Cases

The following test cases will be executed during the testing:

### Functional Testing:

* Login/Signup functionality
* Wallet creation functionality
* Transaction creation functionality
* Wallet backup and recovery functionality
* QR code scanning functionality
* Address book functionality
* Multi-factor authentication functionality
* Notification functionality
* Balance display functionality

### Performance Testing:

* At this point, we will just use lighthouse, but we should test:
* Load testing to simulate concurrent user traffic
* Stress testing to evaluate the system's ability to handle maximum load
* Performance testing to evaluate response time

### Security Testing:

* Penetration testing to identify vulnerabilities and exploits
* Vulnerability scanning to identify potential weaknesses
* Security audit to ensure compliance with security standards

Tools like npm audit, and snyk should be used.

### Testing Schedule

The following testing schedule will be followed:
* Functional testing: 2 weeks
* Performance testing: 1 week
* Security testing: 1 week
* Usability testing: 1 week

### Testing Deliverables

The following deliverables will be produced during the testing:
* Test plan document
* Test cases document
* Test results report
* Bug reports

### Risks and Mitigation

The following risks have been identified during the testing:

* Money loss: Incorrect transactions.
* Inscriptions loss: Incorrect use of utxos for use transactions.
* Security breach: Security testing will be carried out to identify vulnerabilities and exploits.
* Integration issues: Integration testing will be carried out to ensure seamless integration with third-party tools.

### Sign-Off

The final sign-off will be provided by the Danny based on the results of the testing and the acceptance criteria. Once the website release has passed all the testing stages, it will be considered ready for deployment.

### Appendices

* Test cases document
* Test results report
* Bug reports