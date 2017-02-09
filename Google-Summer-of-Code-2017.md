# How to submit a proposal

## General guidelines
Zenodo development takes place on GitHub, where you can find open [issues](https://github.com/zenodo/zenodo/issues).
If you haven't already, make sure you have read the **Elements of a Quality Proposal** section from the Students Guide [here](http://write.flossmanuals.net/gsocstudentguide/writing-a-proposal/). You should read the rest of the Guide, it's crucial for success!
 * Your proposal should follow the structure mentioned there and contain the seven sections (**Name and Contact Information**,... ,**Biographical Information**).
   * Some tips for each section:
      * GSoC proposal submission system should allow you to choose one of the 5 tags, each corresponding to a project on the Ideas List, choose the one according with your project choice.
      * **Related work** - If you have closed any issues on Zenodo tagged `low-hanging-fruit`, include the PR URLs. This will help us assess your technical skills better! Code speaks more than words!
      * **Synopsis** - You might want to include one or two sentences on why you would like to contribute to Zenodo (optional)
      * **Deliverables**
        * Some of the projects require some initial investigation and research, include what you have found. Have you seen a similar feature somewhere else already? Mention it.
        * Don't be afraid to suggest a design or a roadmap for a module which might be "wrong". We mainly want to see if you have gave given the idea enough thoughts and if you understand what type of work given project involves. The fine details of the milestones and deadlines can be worked on later with your mentor.

## Proposal template
```
  Name and Contact Information:
    Firstname, Lastname, email, GitHub handle, twitter handle, Homepage URL,...
  Title:
    Project title - your subtitle (optional)
  Synopsis:
    One or two sentences on why you chose Zenodo from the organizations list and selected this specific project - Do you like the technical challenge? Do you want to see the feature go live?.
    The rest of the synopsis.
  Benefits to Community:
    What problem does my project address? How does it make Zenodo better? How does it make Open Science better?
  Deliverables:
    Plan of work, milestones, deadlines, draft of the idea and proposed solution.
  Related Work:
    Hey, did something similar in the past!. Also, I closed the following Zenodo issues:
    * URL to PR or Issue
    * URL to PR or Issue

  Biographical Information:
    <Your experience, skills, education, work, coding experience, scientific contributions>
```

# Ideas List

All projects from the list require very good knowledge of Python. Previous experience with Flask, Django or other Python web framework is a big plus!. All of the projects require basic knowledge of OOP, relational databases, unless mentioned in **Relevant skills**, then it's treated as strong requirement and good understanding.

## Researcher Profiles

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

**Expected outcome**: A public profile page showcasing a researcher's work.

**Possible mentors**: Krzysztof, Alex

## Metadata extraction from files.
D: 4.5/5, I4Z: 3/5, I4S: 4/5
Extra skills: Search (Elasticsearch DSL), machine learning

* Apache Tika
* Search
* Metadata extraction from different files (CSV).
* Simple recommendation system

## Advanced Data Previewers and Plotting
D: 3.5/5, I4Z: 4/5, I4S: 3/5
Extra skills: Javascript, Angular, Python

* 3D models
* more archive formats, tar.gz, rar
* multiple image galleries/big images scaling/ iiif
* graphs/plots for CSV data
* Geographical metadata support
* Ipython notebook rendering
* Related: https://github.com/zenodo/zenodo/issues/461
* TODO: Find out JS libraries for candidates

## Spam filtering and content classification

**Difficulty**: 5/5

**Relevant skills**: Data modeling (OOP, JSON), Machine Learning (SciKit-learn, NumPy, SciPy), Data Analysis (NumPy, Matplotlib)

* Main target is Communities and Records
* Deliverables
  * MVP: Generic implementation of classifier for JSON data input with simple
    programmatic API and configuration
  * Ideal: Infrastructure documentation for running the tool (maybe Dockerfile),
    Celery tasks, notifications, Basic Results UI
* "Training" dataset could be exported from currently deleted spam records
* Usage of popular ML Python libraries (SciKit, TensorFlow, etc)


## Zenodo CLI
D: 3/5, I4Z:4/5, I4S: 3/5
Extra skills: REST API, Bash

* Wrapper around REST API, with easy to use commands
* Creating new deposits, updating metadata, uploading files