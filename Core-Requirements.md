# Overview

The CMES project consists of a multi-application process which delivers continuing medical training information to people in low-resource locations. The MedStick project will deliver a new, fully tested application which will replace the existing CMES Admin Panel, which is the content management portion of the system. Delivery of the application will include migration of all data from the previous CMES Admin Panel  with no disruption to the functioning of downstream applications.

There are three applications involved in this process.

(We are still in the process of working out requirements for some of the interactions between the applications. What is written here may change.)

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

# Core Rails App Decisions
* Most recent version of Rails
* Use defaults unless there’s a good reason to differ, including asset setup, rails views, Hotwire, etc.
* Install DartSass (the “CSS” option when creating the app; do not use the Boostrap option, which would install Yarn)
* We are using bootstrap but installing it separately

# Data Architecture
See the FigJam for our ERD, including field details where appropriate (to be provided soon).

Changes in architecture internal to the application may be masked by interfaces with existing downstream applications; a core goal is for us to build this app well while minimizing changes to the downstream apps. Ideally we will not require _any_ changes to those apps.

Key changes from existing CMES architecture:
* naming conventions will follow Rails conventions, so field and table name changes will have to be accounted for when scripting data migration from the existing app.
* Authors no longer exist
* Regions are an enumerable; topics can have many regions
* Languages are a model
* States are enumerables

## Topic
Topics are the content heart of the app. Along with their related file uploads, they represent the training materials that are uploaded by providers and delivered to users.
* Belongs to Language
* Belongs to Provider
* Has many taggings (dependent on specifics of tagging solution TBD)
* Has many Training Resources

_Table diagram, including fieldnames from import:_

![Screenshot 2025-01-26 at 8 40 34 PM](https://github.com/user-attachments/assets/aa8eefb1-90dd-44e7-8efd-1ccd5dd03744)

Topics may be archived (see notes on schema). Archival will take the place of deletion in the UI. Actual deletion will only be available to admins and the UI for admins will clearly distinguish between archival and deletion.

Admins have access to all topics. (this is not settled; admins may end up limited to managing providers, users, and their association)

Other users can do everything except delete (they can archive) topics related to their provider.

Changes from existing application:
* Topic volume and issue are no longer needed. Users do not need this or have awareness of it.
* Topic Counter also appears to be defunct (need to confirm).
* Category ID also appears to be defunct (need to confirm).
* Authors are defunct
* Multiple changes to key created field

The two fields storing the creation month and year will be a single date field (Name TBD).  (need to confirm) Created_months in the existing app are mapped in English and Spanish and stored as strings, so we will need to check on the reason for this to make sure they do not meet a need we do not understand.

## Training Resource

The current schema for files has only two non-utility functions: connecting a file to a topic and storing the filename. Both of those can be handled via has_many_attached, though special attention would have to be paid to the file names. However, to allow for future flexibility we are going to build this out as a model owned by a topic and using has_one_attached to store each file.

* Belongs to a topic
* Has one attached [term tbd; the uploaded file]

_Table diagram:_

![image](https://github.com/user-attachments/assets/97be5958-07c9-4b4b-a9e6-8a79cf0151c5)

In the process, we propose two new features:
* individual training resources can be archived. (**need to confirm**)
* An optional filename may be entered which will override the file’s actual name in xml (**if necessary once we have determined those requirements**)

If we are using the existing app’s storage structure, we must validate that filenames are unique within the topic language. They currently look for filenames in one of the two language directories. Implicitly, filenames must be unique in context. This is a scalability issue and, if it cannot be changed, it must be enforced: there can be no filenames that are not unique to the folder(s) in which they may be saved. (**confirm during requirements for system integrations**)

Size limits on files are TBD.

Should support standard content types and prohibit dangerous content types:
* Standard image types: GIF, PNG, JPG, JPEG, SVG (WEBP and AVIF?)
* Video: MP4
* PPT? Others? Specifically no to Word files. (need to confirm)


## Provider

## Language

## Tagging

## Users and Sessions