# OpenLabConnect Overview

## System Architecture

### HIM CORE
We use OpenHIM - The Open Health Information Mediator (OpenHIM) is a middleware component designed to ease interoperability between disparate information systems. It provides secure communications and data governance as well as support for routing, orchestrating and translating requests as they flow between systems.

The OpenHIM enables you to extend its functionality. The OpenHIM has first class support for mediators through its mediator framework. This framework enables mediators to communicate with the OpenHIM-core to register themselves, log the processing that they do and even fetch user defined config.

### Mediator Web/WS
Mediators are separated with OpenHIM-Core. They can be implemented by Java/NodeJS. We choose NodeJS to have consistency with the solution that we have chosen to interface with analyzer.  This mediator is web application which has endpoints to listen incoming request from OpenHIM then invokes a web service from OpenELIS.

### LIS
OpenELIS will provide a web service so that test results can be inserted into the system properly.

### NodeJS
We use NodeJS to interact with the Serial Port, TCP/IP, USB Port of the analyzer. It’s to communicate between Analyzers and HIM. 

### Browser
For user view, OpenLabConnect  is a Single Page Applications (SPAs), which is built on AngularJS.

## Information Flows
### Parse Data
* With NodeJS, OpenLabConnect can communicate with excel file or Analyzer (COM, TCP/IP, ...) and parse raw data to test result data.
* Test result data will be stored in MongoDB.

### Import Into LIS
* Test result data can viewed and edited by user with AngularJS .
* User can transfer test result data from OpenLabConnect to OpenELIS with Mediator.
* Mediator will call web service from OpenELIS to insert data.

## Technical Stack
* NodeJS
* AngularJS
* Express server with nested routing architecture.
* Nodemon with LiveReload for the development process.
* Automatic bower dependencies injection on package install.
* Test suite — Unit tests with Karma & Mocha.
* JSHint integration.
* Sass support.
* Authentication system, with Passport.
* MongoDB, with Mongoose ODM.







