# Introduction

Please apply for GSoC 2021 through Google’s Site [GSoC '21 Website](https://summerofcode.withgoogle.com/get-started/). All applications have to go through Google.

We will be receiving applications within the timeframe allocated by GSoC. Please consult the [GSoC '21 website](https://summerofcode.withgoogle.com/get-started/) for details. For bite-sized issues to work on as part of the community introduction phase, please see the [help wanted issue list](https://github.com/mit-cml/appinventor-sources/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).

This is the list of projects we are proposing for the summer; you can choose one or more projects from the list, or come up with your own project. Also note that these projects could be worked on outside GSoC if you would like to volunteer during the summer.

## Information for students

### How to apply

Follow [these instructions](https://docs.google.com/forms/d/1hmD-KpAxbvrIe1k0smr7qGvfCxBvST6_KaJisw9nGFg) to apply. Also note that you will have to go through the normal application in the [GSoC '21 website](https://summerofcode.withgoogle.com/get-started/) and register yourself as a student.

# Potential Projects

This is what you might expect from projects in the list below:
* Brief explanation: An explanation of what the project is about. Please note that this might be just an idea, and as part of your work in the project you will be defining and scoping the project.

* Expected results: What would be expected from this particular project at the end of the summer. Again, this might not be super specific at this stage, and the expected results might change and be redefined during the summer.

* Knowledge Prerequisite: A brief list of the technologies needed in order to work on this project.

* Difficulty and estimated time: An estimation of the effort needed for the particular project (legend: `Easy || Medium || Hard`) and a rough estimation if the project would take the whole summer, or less than that.

* Mentor: The currently active team member you will probably be working with during the summer (this can also change depending on which projects are chosen).


---

# Projects list

## Blocks Editor Projects
Several projects involve the App Inventor Blocks editor. The main language used in these projects is JavaScript with the Google Closure and Blockly libraries.

### Blocks Debugger

Brief explanation: Nobody writes perfect code, so a key skill that developers need to learn is how to effectively use tools for debugging code. App Inventor lacks debugging tools that are typically found in other development environments, such as the ability to review a stack trace when an error occurs, or to pause and resume execution when conditions are met to inspect the state of the program. This project will begin by implementing a stack capture and viewer tool, and time permitting will explore the challenges of implementing a "stepper" debugger.

Difficulty and estimated time: Advanced. This project will take the whole summer, and is recommended for GSOC applicants who have some experience working with App Inventor already.

Knowledge Prerequisite: JavaScript, and some Java. Familiarity with Scheme is highly desirable.

Mentor: Evan Patton


## Designer Projects
A number of improvements for the Designer view. This part of the system is built mainly with Java using the Google Web Toolkit.

### Multiple file uploads
Brief explanation: The current designer only allows uploading one asset at a time. If you need to upload 10 images, you need to do the process 10 times. It would be a much better experience to be able to upload a number of assets in one go.

Expected results: An improvement in the currently existing file chooser that allows multiple uploads for assets.

Difficulty and estimated time: Easy; no more than a couple of weeks including testing.

Knowledge Prerequisite: Java and familiarity with GWT.

### Autopublish AIA for Help/Support

### Shortcuts for project actions
Brief explanation: It would be very useful to be able to download the sources or the apk directly from the projects page.

Expected results: A new layout for the My Projects page from which a new set of options for downloading different packages are shown. There's some initial work done on this so it could be expanded during the summer.

Knowledge Prerequisite: Java and familiarity with GWT.

Difficulty and estimated time: Easy; 3 to 4 weeks including testing.

### Drag a set of blocks

### Unified user interface around picking colors in both blocks and designer

### Update to My Projects view - or alternative view

### Animation Improvements
#### Set origin coordinates for image sprites using standard coordinates
#### Glide block as in Scratch
#### Set origin
#### Touching -- currently treats all sprites as rectangles and checks for overlaps. This could be updated to a more useful algorithm

## Component Projects

### Automated Component Testing

Brief explanation: App Inventor has implemented a JUnit framework for automated testing of our Java codebase. However, great strides still need to be made in testing coverage of existing code, including the design of meaningful automated tests.

Expected results: Accurate, meaningful test suites for at least one existing component in App Inventor that demonstrates comprehensive knowledge of the functionality of the component. Preferably, this will be complete for several components, but exact scope will be set as we discover together the effort and time involved.

Knowledge prerequisite: JUnit, Roboelectric Android framework

Difficulty and estimated time: Medium; meaningful work can be complete in 1-2 months. It can easily be extended into an all-summer project.

### GWT Unit Testing (Powermock)

## Prototypes and Proofs of concept
This is a list of more research oriented projects. They might not be merged into the main repository straight away, but prototyping projects are very important in Open Source.

### Built-In Block Extensions
Add the ability to add built-in blocks 
Extensions Library
Brief Explanation: As described in the previous project, we now have the ability to add external extensions to App Inventor. We would like to host a library of potential extensions that people might want to add to their projects. This might include extensions that use Bluetooth Low Energy to interface with the Internet of Things. Remote sensors, Arduino’s or other external devices that someone might want to interact with from their phone or tablet.

Expected results: A working extension that performs a useful task that can be loaded into App Inventor.

Knowledge Prerequisite: Java and familiarity the Android SDK. Knowledge of any devices you might want to interface with.

Difficulty and estimated time: Moderate; The exact amount of work will depend on the complexity of the proposed extension.

