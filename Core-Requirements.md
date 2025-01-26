# Overview

MedStick provides the content management portion of a multi-application process which ultimately delivers continuing medical training information to people in low-resource locations. There are three applications involved in this process.

We are still in the process of working out requirements for some of the interactions between the applications. What is written here may change.

## MedStick (formerly CMES Admin Panel)

Users representing medical training providers log into MedStick. They create a Topic, mark that Topic as being in a particular language, upload individual Training Materials which are associated with that topic, and tag the topic for search purposes. 

## XML Builder
[The XML Builder](https://github.com/techieswithoutborders/xml_generation) constructs XML files describing the uploaded topics, resources, and taggings. The app prepares a set of xml files for each language:
* providers
* new topics
* top topics
* tags
* tags and titles
At this point in the process, the MedStick team thinks it is possible we may deliver the XML from MedStick directly, but that is not certain.

## CMES Pi
[The CMES Pi application](https://github.com/techieswithoutborders/cmes_pi_builder), running on a Raspberry Pi or a similar device, downloads that information and presents an interface which allows local health providers to find and view the topics and their related training materials.

# Requirements
The MedStick project will deliver a new, fully tested application which will replace the existing CMES Admin Panel. Delivery of the application will include migration of all data from the previous application with no disruption to the functioning of downstream applications.
## Core Rails App Decisions
* Most recent version of Rails
* Use defaults unless there’s a good reason to differ, including asset setup, rails views, Hotwire, etc.
* Install DartSass (the “CSS” option when creating the app; do not use the Boostrap option, which would install Yarn)
* We are using bootstrap but installing it separately

## Data Architecture
See the FigJam for our ERD, including field details where appropriate (to be provided soon).

Changes in architecture internal to the application may be masked by interfaces with existing downstream applications; a core goal is for us to build this app well while minimizing changes to the downstream apps. Ideally we will not require _any_ changes to those apps.

Key changes from existing CMES architecture:
* naming conventions will follow Rails conventions, so field and table name changes will have to be accounted for when scripting data migration from the existing app.
* Authors no longer exist
* Regions are an enumerable; topics can have many regions
* Languages are a model
* States are enumerables
