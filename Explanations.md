## What is this?

This repository ([github.com/casics/overview](https://github.com/casics/overview)) holds the files used to create the landing page for http://casics.org, which is also the page seen at https://casics.github.io/overview.  The landing page is currently a single page.  This wiki contains notes about the configuration and other meta information about this repository.

## Configuration for casics.github.io

To make this repository's contents appear at the address https://casics.github.io/overview, a repository administrator needs to visit the _Settings_ tab in this repo in GitHub and configure the _GitHub Pages_ subsection.  In that section, set the options as follows:

* the source needs to be set to the `master branch` of the git repo
* there is no theme (this repo has its own files for that)

## Configuration for casics.org

This requires a combination of settings in two different services: GitHub and the domain name service provider (which is currently Joker.com).

1. Visit the configuration section of the domain name service provider, and set up the `A` record for `casics.org` and `www.casics.org`.  GitHub's instructions and the appropriate GitHub IP addresses are described at https://help.github.com/articles/setting-up-an-apex-domain/.  For Joker.com, the section for configuring the records is in the "DNS" section for the domain.
2. Next, visit the _Settings_ tab in this repo in GitHub and configure the _GitHub Pages_ subsection.  In that section, write `casics.org` in the the _Custom domain_ field and click the `Save` button.