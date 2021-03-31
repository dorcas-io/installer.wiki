## Business Edition - Installation Guide

This provides a guide on how to install the **Business** edition of the Hub.

### What is the Hub

The Dorcas Hub (Business Edition) is free,  fully-featured, open-source suite of business tools for customer management, HR & payroll, financials, e-commerce and sales functionality busineeses need to operate efficient automation.

If you want to run your small or medium scale business digitally and efficiently with automated tools, look no further.

### How to Install

We provide deployment guides for both production use (for businesses that wish to start using) and development use (for developers that wish  to evaluate and deploy for businesses w/o enhancements).

#### Production (for Businesses)

Chances are that you will not be hosting the software on your local PC so so we have provided easy to use installation links with the top business providers such as:
- [Heroku](#dorcas-business-with-heroku)

##### Deploying with Heroku (#dorcas-business-with-heroku)

This assumes you have (or your business has) a Heroku account. If not [create one here](https://signup.heroku.com/). Also ensure account is VERIFIED by adding a payment card. Login to the account.

Setup the installer on your Mac or Ubuntu PC, the following are requirements:

- Git
- Node & NPM
- Docker Desktop
- Ansible (if running the installer developer mode)

  Once these are present, run this on a command line:

```
$ npm i @dorcas-io/dorcas-installer
$ dorcas deploy --business --platform heroku --email youremail@gmail.com
```

<!--Once logged in, click the button below:

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/dorcas-io/installer/tree/main)-->

### Support or Contact

Have any queries? Send an email to **support@dorcas.io** <!--or [visit the website](https://dorcas.io) and we’ll help you.-->

---
