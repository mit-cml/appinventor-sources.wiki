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

* Knowledge Prerequisite: A brief list of the technologies needed in order to work on this project.

* Mentor: The currently active team member you will probably be working with during the summer (this can also change depending on which projects are chosen).


---

# Projects list

## Blocks Editor Projects
Several projects involve the App Inventor Blocks editor. The main language used in these projects is JavaScript with the Google Closure and Blockly libraries.

Knowledge Prerequisites: javascript. The Blocks Editor is written primarily in javascript. Java and GWT are also useful.

### Drag a set of blocks
Brief explanation: A feature allowing a user to drag-select multiple blocks and move them as a group as shown in the example image
![](https://community.appinventor.mit.edu/uploads/default/original/3X/9/7/97b50315508b386bc2a244aec39a076843851814.png)

### Unified user interface around picking colors in both blocks and designer
Brief explanation: Different representations for colors are used in different places in MIT App Inventor.
* The GUI color picker used in the designer (e.g. BackgroundColor) is HEX
* The Blocks Editor uses RGB for blocks in the Colors drawer
* The "Do It" testing command, accessed by right-clicking a collection of blocks, uses an integer

Change all colors to use the same representation.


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


### Update to My Projects view - or alternative view


## Component Projects
These projects involve component code that runs on Android devices. 
Knowledge prerequisite: Java

### Animation Improvements
Brief explanation: The sprite animation features of MIT App Inventor have lots of room for improvement. Some suggestions are:
* Set origin coordinates for image sprites using standard coordinates
* Glide block as in Scratch (https://www.youtube.com/watch?v=Ej0Gb_hwvZk)
* Touching: The current algorithm that checks for sprites touching each other treats them as rectangles and checks for overlaps. This could be updated to a more useful algorithm

## Testing Projects

### Automated Component Testing

Brief explanation: App Inventor has implemented a JUnit framework for automated testing of our Java codebase. However, great strides still need to be made in testing coverage of existing code, including the design of meaningful automated tests.

Expected results: Accurate, meaningful test suites for at least one existing component in App Inventor that demonstrates comprehensive knowledge of the functionality of the component. Preferably, this will be complete for several components, but exact scope will be set as we discover together the effort and time involved.

Knowledge prerequisite: JUnit, Roboelectric Android framework

Difficulty and estimated time: Medium; meaningful work can be complete in 1-2 months. It can easily be extended into an all-summer project.

### GWT Unit Testing (Powermock)

https://powermock.github.io/

## Prototypes and Proofs of concept
This is a list of more research oriented projects. They might not be merged into the main repository straight away, but prototyping projects are very important in Open Source.

### Built-In Block Extensions
Add the ability to add built-in blocks 
Extensions Library
Brief Explanation: We have the ability to add external extensions to App Inventor. We would like to host a library of potential extensions that people might want to add to their projects. This might include extensions that use Bluetooth Low Energy to interface with the Internet of Things. Remote sensors, Arduino’s or other external devices that someone might want to interact with from their phone or tablet.

Expected results: A working extension that performs a useful task that can be loaded into App Inventor.

Knowledge Prerequisite: Java and familiarity the Android SDK. Knowledge of any devices you might want to interface with.

Difficulty and estimated time: Moderate; The exact amount of work will depend on the complexity of the proposed extension.

