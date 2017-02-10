# Introduction

Welcome to Zenodo's Google Summer of Code 2017. On this page you will find all necessary information related to GSoC and getting started with Zenodo. If you find any information missing, let us know and we'll include it.

# Table of Contents

1. [General Information](#general-information)

1. [How to contact us](#how-to-contact-us)

1. [**Ideas List**](#ideas-list)
  1. [Researcher Profiles](#researcher-profiles)
  1. [Research data metadata extraction](#research-data-metadata-extraction)
  1. [Advanced Data Previewers](#advanced-data-previewers)
  1. [Spam filtering and content classification](#spam-filtering-and-content-classification)
  1. [Zenodo CLI](#zenodo-cli)

1. [How to submit a proposal](#how-to-submit-a-proposal)
  1. [Guidelines](#guidelines)
  1. [Proposal template](#proposal-template)

1. [Mentors](#mentors)

# General Information

## Code and documentation
Zenodo's main code lives on GitHub repository [https://github.com/zenodo/zenodo](https://github.com/zenodo/zenodo).

The developer documentation can be found at [http://zenodo.readthedocs.io](http://zenodo.readthedocs.io). It contains a getting started guide on how to setup up Zenodo locally. Contact us if you get stuck.

Zenodo is largely based on Invenio, a general purpose digital library software, initially created and developed by CERN, and now with many other scientific institutes worldwide. Most of the projects will involve adding something to an already existing Invenio module (or creating a new one), and then writing an integration layer in Zenodo.

To get familiar with Invenio, please take a look at [http://invenio.readthedocs.io](http://invenio.readthedocs.io). Because Invenio is used by so many libraries and institutes worldwide it was designed in a highly modular fashion, with each module being a separate repository installed with pip. You can think of them as plugins, or extensions.

You can find the full collection of Invenio modules at [https://github.com/inveniosoftware](https://github.com/inveniosoftware). Invenio modules are named like "Ivenio-Foo". To see what modules Zenodo is using, just take a look at Zenodo's ``setup.py`` list [here](https://github.com/zenodo/zenodo/blob/master/setup.py#L100-L138).

## Production and Test instances

A production instance of Zenodo lives at [https://zenodo.org](https://zenodo.org). Feel free to create an account and publish any papers, thesis or any scientific output you might have, but **don't create "Test" records here**. This is a production instance, and every time you publish a test record, we register a [DOI](https://en.wikipedia.org/wiki/Digital_object_identifier). It's the real deal.

For testing we have setup up a Sandbox server: [https://sandbox.zenodo.org](https://sandbox.zenodo.org). You don't have to worry about spamming Sandbox - information stored there is not propagated anywhere else and we wipe it clean once in a while anyway. **Especially use Sandbox when testing REST API**.

## Discussion channels

We do our main chatting and discussions on Gitter: [https://gitter.im/zenodo/zenodo](gitter.im/zenodo/zenodo). Feel free to stop by to say Hi, and mention that you're a GSoC student :)

Development discussions (other than quick questions on Gitter), should be done on GitHub Issues [https://github.com/zenodo/zenodo/issues](https://github.com/zenodo/zenodo/issues). Gitter is great for rapid chat, but not so good for big discussions, planning of searching chat history.

## Before you submit a proposal.

This might be one of the most important sections from this guide, as it describes how to successfully apply with us, what we can offer to you as mentors, and what we expect from you during this GSoC. Please read it carefully, it's crucial to success!

Before you submit a proposal, please make sure you have completed the following:

1. Install Zenodo locally, load the demo records and play around.

1. Get familiar with the Zenodo source code. Zenodo is based on Invenio framework. Most of your code will end up being an Invenio module, with a small layer of Zenodo code on top of it.

1. Demonstrate your skills by challenging some of the issues on our GitHub repo tagged as [``low-hanging-fruit``](https://github.com/zenodo/zenodo/labels/low-hanging%20fruit).

1. Contact us! We want you to discuss your project idea with us, see how you attack the problem and how dedicated you are.

### What Zenodo can offer and what we expect

Zenodo is part of our daily jobs. Thanks to that we can offer you a high availability of our guidance and mentorship during working hours (8:00-18:00 CEST), and some availability outside and on the weekends. We are researchers, educators and tutors ourselves and we have experience with mentoring interns, students as well as GSoC students. We have dedicated part of our daily jobs-time during GSoC specifically for GSoC mentorship, so we can make this a great learning experience for you.

We expect a similar dedication from you.

If you plan on getting any other secret cool internships or side jobs this summer, please don't apply with us. We know that this is a remote job, and you might think you'll be able to pull it off, but trust us, it won't be the same and we'll notice... We promise to take our job seriously, if you don't, you'll just waste a spot for somebody that would have really enjoyed it, and used this opportunity to the fullest.

By participating in GSoC with us, you will not only have a chance to improve your coding skills, but you'll learn a lot about Open Science. If you successfully complete your project, we hope you will stay with us. We can give you tips on how you can continue your journey with Zenodo. Implement a cool service on top of Zenodo? Perhaps code Zenodo as part of a BSc/MSc thesis? Want to use Zenodo data for a cool machine learning or other research project? Ask away, and we'll be happy to help and guide you further!

# How to contact us

The best and recommended way to contact us is to go to our Gitter channel: [https://gitter.im/zenodo/zenodo](https://gitter.im/zenodo/zenodo)

If you have some issues or administrative question, which require private communication you can contact our organization admins Krzysztof (Gitter PM: https://gitter.im/krzysztof email: k.nowak@cern.ch) or Alex (Gitter PM: https://gitter.im/slint , email: a.ioannidis@cern.ch).

For questions regarding problems with setting up you development environment or project ideas use our main Gitter channel, this way the whole team can pitch-in to help you faster.

Finally, for general questions about Zenodo you can also write an email to info@zenodo.org, but it's preferred to use any of the previous method.

# Ideas List

#### Basic requirements:

All projects from the list require very good knowledge of **Python**. Previous experience with **Flask**, **Django** or other Python web framework is a big plus!.

All of the projects require good knowledge of **Object Oriented Programming** and **relational databases** (knowledge of PostgreSQL, SQLAlchemy is a big plus!).

#### Extra requirements:

Most projects require some basic knowledge of **Elasticsearch** and asynchronous tasks (**Celery**) and some basic Frontend skills (**AngularJS**, **Javascript**, **HTML+Bootstrap**).

Some of the projects also require some code/API design skills, either REST API design, class structure design or JSON Schema design.

Two projects require specialized knowledge of **Machine learning**, **Data analysis** and the corresponding Python tools (**Scikit-learn**, **NumPy**, **Matplotlib** and others).

We don't expect you to know all of the extra requirements, but basic requirements should be met. And, of course, the more of the extra requirements you already know, the better!

#### Projects difficulty

The project difficulty span from a 2nd-5th Semester BSc Computer Science course (Difficulty: 2.5 - 4) to an advanced class in MSc Computer Science course (4.5 - 5.0).

All projects from the list involve:

* Initial planning and design of the module or a feature
* Coding and writing unit tests
* Developer's (and sometimes User's) documentation.

Those have to be accounted for in the proposal's **Deliverables**.

## Ideas:

### Researcher Profiles

**Difficulty:** 3/5

**Relevant skills:** Data modeling (OOP, databases), Frontend (Javascript/AngularJS), Search (Elasticsearch DSL), REST API

Currently Zenodo does not offer any public pages for the researchers to showcase their work. We would like to build something simple (similar to GitHub user profiles), and relevant to readers. Prior to taking on this project we encourage you to look for other research/work social sites (GitHub, Orcid.org, Researchgate, Academia.edu, Linkedin, etc.) with user profiles and try to come up with a nice mix of features. If you want you can even create a quick profile page mockup and include it in the proposal (you will need include a URL).

Some suggestions on profile-relevant information:
* List of Zenodo records, with highlighted recently added papers, top articles by researcher.
* Researcher activity (Contributions calendar ala GitHub)
* Researcher "branding": Picture, Short Bio, "Skills", "Interests", etc.
* Profiles might include a simple messaging system - How can you contact this researcher?
* "Following" other users.
* Some basic statistics about the researcher's total contribution.

**Expected outcome**: A public profile page showcasing a researcher's work. A REST API endpoint allowing to query for researcher profile.

**Possible mentors**: Alex, Krzysztof, Jose

### Research data metadata extraction

**Difficulty**: 4.5/5

**Relevant skills**: Data modeling (OOP, JSON Schema), Search (Elasticsearch DSL), Apache Tika, Simple Data Visualization (Matplotlib)

Data stored on Zenodo would have very little meaning if it wasn't for the metadata. Metadata is simply data that describes the data (so meta!). At the moment when you upload a paper, piece of data or software to Zenodo, you are required to provide some basic metadata on the content. This is provided by the user, but perhaps we could let the data speak for itself! The basic idea of this project is to create a simple module which will take a single piece of data (a file), and depending on its format, output a some basic metadata, such as: Title, Abstract, Keywords, Authors (from PDFs), or even other such as image metadata, .CSV labels, Geo-spatial information, audio information, video metadata. It's a lot of different formats to handle, but you can use off the shelf tools! A large part of this project will be the design of a JSON Schema, which will standardize the expected output from this module, as well as allow to search the metadata.

Some relevant technologies:
* Apache Tika
* Metadata extraction from different files (CSV, FITS, PDF)

**Expected outcome**:

* An Invenio module capable of ingesting files from the system, processing them according with the filetype, and resulting in an extracted metadata JSON.
* Module should be generic and allowing for further extension with other file formats in the future.
* Part of the project can involve the analysis of the extraction algorithms and visualization of the results, e.g.: How accurate are the extracted titles?

**Possible mentors**: Krzysztof, Alex

### Advanced Data Previewers
**Difficulty**: 3-4 / 5 (Depending on the amount of previewers proposed for a Project)
**Relevant skills**: Strong frontend skills (Javascript, Bootstrap, HTML).

Users can take a peek into the data currently stored on Zenodo without need to download it.
At the moment only a handful of formats are supported: CSV, PDF, TIFF, PNG, JPG and ZIP.
It would be great to extend it with more formats (Ipython notebook, geographical metadata previewing, 3D models, Plotting of CSV data), as well as improve our image previewing to support [IIIF](http://iiif.io/), so that large images can be scaled, rotated and cropped.

This project is heavy into Frontend work and requires strong knowledge of JavaScript. Nonetheless, it can involve using mostly some of the off-shelf tools and libraries, with only small JS integration layer.

This project also involves some investigation. In your proposal, feel free to recommend some of the libraries for data previewing you might have found or used elsewhere!

Some more ideas:
* GitHub Issue on research data previewing: https://github.com/zenodo/zenodo/issues/461
* In-browser 3D models previewing library: http://vcg.isti.cnr.it/3dhop/
* Extension of archive previewing formats with TAR.GZ and RAR
* Multiple-image galleries for records with more than one image
* Plotting of CSV data (simple 2D scatter plot)
* Jupyter notebook previewing

**Expected outcome**:

* Extension of the [Invenio-Previewer](https://github.com/inveniosoftware/invenio-previewer) with richer previewers and more previewing formats
* Integration of IIIF into image previewer

**Possible mentors**: Alex, Lars

### Spam filtering and content classification

**Difficulty**: 5/5

**Relevant skills**: Data modeling (OOP, JSON), Machine Learning (SciKit-learn, NumPy, SciPy, TensorFlow), Data Analysis (NumPy, Matplotlib)

**Note: This is a challenging project, but offering a research flavor. Great for PhD students!**.

Zenodo as many open repositories, will sooner or later will have to face the problem with spam content.
The idea of this project is to analyze current Zenodo records metadata (which is public domain - CC0), and do some basic data analysis to determine whether we can train a classifier of spam records (you can count on us to help you gather the already labelled spam records on Zenodo). The classifier can be off-the-shelf open source tool, but also a custom implementation of some classifier.

Moreover, since this problem can be treated more generally, it would be even better to create a module for general metadata classification and training of the different classifiers, e.g.: classification of records by scientific domain, abstract similarity, topic similarity. This way, it can be built as a foundation for the paper recommendation system (as well as a spam filter). The result of such classifier would be a small piece of metadata information (JSON), which can then be plugged into our search engine.

**Expected outcome**:
  * Initial data analysis of current Zenodo records based on spam records.
  * Implementation of a Generic Invenio record classifier module for JSON data input with simple programmatic API and configuration.
    * Extendible with classifiers through entry-points.
  * Classifier can either be run as part of the main Flask application (with Celery tasks to off-load the main application from the heavy computation), or a stand-alone service with REST API.
  * Infrastructure documentation for running the tool (a Dockerfile), with tasks, notifications, results UI

**Possible mentors**: Alex, Krzysztof

### Zenodo CLI

**Difficulty**: 2.5/5

**Relevant skills**: REST API, Data modeling (OOP, CLI design)

There are two ways to get content into Zenodo - using the web interface or by writing a script (or use curl) which will call our REST API (see the REST API documentation here: https://zenodo.org/dev). Web interface way is quite easy, but can be cumbersome for large files or uploading multiple records at the same time. REST API is powerful, but requires programming knowledge or CURL and Bash skills.

A perfect solution would be to create a simple Zenodo command line interface tool, which will allow users to perform batch operations without the need for any programming or scripting knowledge.
Users would be able to upload data directly from remote machines without graphical interface (e.g. servers), or upload huge datasets (hundreds of Gigabytes) by leaving the script running on a Tmux session instead of keeping the browser window alive for several days. All of that would come without the need to know the REST API, or any scripting, only reading up on the help of the tool itself.

NOTE: This projects requires almost no coding on the main Zenodo repository. Instead, it's a stand-alone application which will talk with Zenodo's REST API. Nonetheless, it will have to follow the coding guidelines and coding style of our main codebase.

The project will involve:
* Reading, testing and very good understanding of Zenodo [REST API](https://zenodo.org/dev)
  * **Use our [Sandbox](https://sandbox.zenodo.org/) instance for testing!**
* Propose a clean set CLI instructions for common actions such as:
  * CRUD operations on a deposit
  * Files upload
  * Record publishing
  * Editing record's metadata
  * Retrieve search results from the CLI with JSON a response, e.g.: ``zenodo_cli search "The First Black Holes in the Cosmic Dark Ages"`` (prints the JSON response from the server).
* Write a self-documented CLI in Python, using [click](http://click.pocoo.org/5/) library
* Optional but recommended - Write a CLI as a generic Invenio-CLI module and configurable to be a service-specific CLI.

**Expected outcome**: A CLI tool which you can install with ``pip install zenodo-cli``. Apart from the technical documentation, the tool will require a detailed user guide with examples.

**Possible mentors**: Krzysztof, Lars, Jose

# How to submit a proposal
In this section you will the information on how to write a good proposal. Please read the guidelines carefully. You can use the template included below.
## Guidelines
If you haven't already, make sure you have read the **Elements of a Quality Proposal** section from the Students Guide [here](http://write.flossmanuals.net/gsocstudentguide/writing-a-proposal/). You should read the rest of the Guide, it's crucial for success!
 * Your proposal should follow the structure mentioned in the **Elements of a Quality Proposal** and contain the seven sections (**Name and Contact Information**,... ,**Biographical Information**). Some extra tips and requirements:
   * GSoC proposal submission system should allow you to choose one of the 5 tags, each corresponding to a project on the Ideas List, choose the one according with your project choice.
   * **Related work** - If you have closed any issues on Zenodo tagged `low-hanging-fruit`, include the PR URLs. This will help us assess your technical skills better! *Code speaks more than words!*
   * **Synopsis** - You might want to include one or two sentences on why you would like to contribute to Zenodo, and why you chose this projects.
   * **Deliverables**
     * Some of the projects require some initial investigation and research, include what you have found. Have you seen a similar feature somewhere else already? Mention it!
     * Don't be afraid to suggest a design or a roadmap for a module which might be "wrong". We want to see if you have gave given the idea enough thoughts and if you understand what type of work given project involves. The fine details of the milestones and deadlines can be worked on later with your mentor. Nonetheless, be specific and treat it as a real Software Engineering work plan.
 * Document should not be too long (2-4 pages). Feel free to write longer document if you prefer, but please stay relevant to the project.
 * You can use the template below to start on your proposal.

## Proposal template

##### Name and Contact Information:
  Firstname Lastname, email, GitHub handle, twitter handle, Homepage URL, Skype/Hangouts handle for video conferencing
##### Title:
Project title - your subtitle (optional)
##### Synopsis:
One or two sentences on why you chose Zenodo from the organizations list and selected this specific project - Do you like the technical challenge? Do you want to see the feature go live?.

The rest of the synopsis.
##### Benefits to Community:
What problem does my project address? How does it make Zenodo better? How does it make Open Science better?
##### Deliverables:
Plan of work, milestones, deadlines, draft of the idea and proposed solution.
##### Related Work:
Hey, did something similar in the past!. Also, I harvested the following Zenodo low-hanging-fruits:

* URL to PR or Issue
* URL to PR or Issue

##### Biographical Information:
Your education, work experience, coding skills, education, scientific contributions, open source contributions and more

# Mentors

* Krzysztof Nowak
  * Roles: Organization Admin, Mentor
  * Gitter: [https://gitter.im/krzysztof](https://gitter.im/krzysztof)
  * Email: k.nowak@cern.ch
* Alexander Ioannidis
  * Roles: Organization Admin, Mentor
  * Gitter: [https://gitter.im/slint](https://gitter.im/slint)
  * Email: k.ioannidis@cern.ch
* Lars Holm Nielsen ![](https://avatars3.githubusercontent.com/u/1698163?v=3&s=80)
  * Roles: Mentor
  * Gitter: [https://gitter.im/lnielsen](https://gitter.im/lnielsen)
  * Email: lars.holm.nielsen@cern.ch
* Jose Benito Gonzalez
  * Roles: Mentor
  * Gitter: [https://gitter.im/jbenito3](https://gitter.im/jbenito3)
  * Email: jose.benito.gonzalez@cern.ch
|  |  |  |  |  |
|--|--|--|--|--|
| ![](https://avatars1.githubusercontent.com/u/656365?v=3&s=80) | Krzysztof Nowak | Organization Admin, Mentor | Gitter: [https://gitter.im/krzysztof](https://gitter.im/krzysztof) | Email: k.nowak@cern.ch |
| ![](https://avatars3.githubusercontent.com/u/1814661?v=3&s=80) | Alexander Ioannidis | Organization Admin, Mentor | Gitter: [https://gitter.im/slint](https://gitter.im/slint) | Email: a.ioannidis@cern.ch |
| ![](https://avatars3.githubusercontent.com/u/1698163?v=3&s=80) | Lars Holm Nielsen | Mentor | Gitter: [https://gitter.im/lnielsen](https://gitter.im/lnielsen) | Email: lars.holm.nielsen@cern.ch |
| ![](https://avatars0.githubusercontent.com/u/717470?v=3&s=80) | Jose Benito Gonzalez | Mentor | Gitter: [https://gitter.im/jbenito3](https://gitter.im/jbenito3) | Email: jose.benito.gonzalez@cern.ch |
