# Introduction

Welcome to Google Summer of Code with MIT App Inventor.

We have an application process in addition to Google's application process. You must do both. Please apply to Google for GSoC through [Google’s Website](https://summerofcode.withgoogle.com/get-started/). All applications have to go through Google.

We will be receiving applications within the timeframe allocated by GSoC. Please consult the [GSoC website](https://summerofcode.withgoogle.com/get-started/) for details. For bite-sized issues to work on as part of the community introduction phase, please see the [help wanted issue list](https://github.com/mit-cml/appinventor-sources/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).

Below is the list of projects we are proposing for the summer; you can choose one or more projects from the list, or come up with your own project. Also note that these projects could be worked on outside GSoC if you would like to volunteer during the summer.

## Information for students

### How to apply

[Our application form for GSoC 2025 is here](https://docs.google.com/forms/d/e/1FAIpQLScxYQfEYtplIpTI1g_SvFP0tNEolfsLzYaTgUgdks_8KF_7qA). Additional instructions are linked from the application form.

# Potential Projects

This is what you might expect from projects in the list below:

* Brief explanation: An explanation of what the project is about. Please note that this might be just an idea, and as part of your work in the project you will be defining and scoping the project.

* Technical Difficulty: A rough idea of how difficult the project is given knowledge of the language but not necessarily the knowledge of the frameworks involved.

* Estimated Time Commitment: An estimate for the total number of hours required to be spent on the project to produce a working solution with testing.

* Knowledge Prerequisite: A brief list of the technologies needed in order to work on this project.

* Potential Mentor: The currently active team member you will probably be working with during the summer (this can also change depending on which projects are chosen).


---

# Projects list

## Artificial Intelligence Projects

### AI components for Android and iOS

**Brief Explanation:** App Inventor has a growing offering of artificial intelligence and data science features. You can find Anomaly Detection, Regression, and Chatbot components currently in the designer. Others exist as Android-only extensions. Re-implement these as core App Inventor components in both Android (most code will be reusable), and iOS (entirely new).

All components should inherit from a common superclass, which can be designed with the help of the App Inventor team.

* 2025 components TBD

**Technical Difficulty:** Medium

**Estimated Time Commitment:** 175 hours for two components and 350 for all four.

**Knowledge Prerequisites:** Swift, Java.

**Potential Mentors:** David Kim, Evan Patton


### Property editor for creating transfer-learning ML models

**Brief Explanation:** Our Personal Image Classifer (PIC) and Personal Audio Classifer (PAC) extensions use external websites to build and train models. Those models then have to be exported and imported into App Inventor. It's a cumbersome process. 
* PIC: https://classifier.appinventor.mit.edu/
* PAC: https://c1.appinventor.mit.edu/

Build these sites as property editors in core App Inventor.

**Technical Difficulty:** Hard

**Estimated Time Commitment:** 350 hours

**Knowledge Prerequisites:** Java, GWT, Javascript.

**Potential Mentors:** Jeff Schiller


### Trainable ChatBot interface and AI component

**Brief Explanation:** App Inventor has a growing offering of artificial intelligence features and is looking to add more cutting-edge AI learning experiences. We are looking to build a tool to create a trainable and customizable ChatBot that can be imported into an App Inventor app. This would be a similar experience to our Personal Image Classifer (PIC) and Personal Audio Classifer (PAC) extensions wherein there are external websites to build and train models, and these models are then exported and imported into App Inventor.
* PIC: https://classifier.appinventor.mit.edu/
* PAC: https://c1.appinventor.mit.edu/

Familiarity with RAG implementations and SLMs will be helpful.

**Technical Difficulty:** Hard

**Estimated Time Commitment:** 350 hours

**Knowledge Prerequisites:** Java, GWT, Javascript.

**Potential Mentors:** Natalie Lao

## Designer Projects

Improvements for the Designer view. This part of the system is built mainly with Java using the Google Web Toolkit.

 ### Responsive (Mobile phone) layout

**Brief Explanation:** In 2023, App Inventor rolled out an extensive refactor of our user interface to support GWT's UiBinder framework. This allows us to provide multiple user interface layouts based on device or user preferences. We see a growing number of users accessing App Inventor with mobile phones, and handheld devices are globally more accessible than desktops or laptops. We would like to provide a user interface option that makes App Inventor a more practical option for small screens. 

**Technical Difficulty:** Medium

**Estimated Time Commitment:** 350 hours

**Knowledge Prerequisites:** Java, GWT, UiBinder.

**Potential Mentors:** Susan Lane



## iOS Projects
 ### iOS versions of Android components 
MIT App Inventor was original written to build projects for Android. We have released an iOS version of the Companion, but there are still components that have not been ported. The current status of iOS component development can be found at [Does App Inventor Run on iOS?](http://doesappinventorrunonios.com/). This components are implemented for Android, and the Java source can be used as reference for the swift implementation. Most components with substantial unimplemented features could make a good project. 

Exclude: Lego Mindstorms

Of particular interest: File component (under Storage), ListView (under User Interface), several sensor components for sensors supported by iOS (Not all sensors can be ported to iOS due to lack of hardware support), Spreadsheet, Chart, BluetoothLE, Micro:bit, AI extensions

Note: The GSoC applicant needs to have access to a Mac computer. We can't provide this. 

  **Technical Difficulty:** Medium or Hard

  **Estimated Time:** 175 or  350 hours

  **Knowledge Prerequisite:** Swift

  **Potential Mentors:** Evan Patton, Susan Lane, David Kim

 ### iOS versions of Kodular components
We are working with [Kodular](https://creator.kodular.io) to implement some of their component in App Inventor. These components will need iOS implementations in addition to Android.

Of particular interest: ???


  **Technical Difficulty:** Medium or Hard

  **Estimated Time:** 175 or  350 hours

  **Knowledge Prerequisite:** Swift

  **Potential Mentors:** Diego or Vishwas

**Example Android Sources**

* [gsoc/connectivity-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/connectivity-components): BluetoothAdmin, Download, Network, WiFiAdmin components
* [sensor-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/sensor-components): FingerPrint component
* [gsoc/utility-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/utility-components): Encrypt, KeyguardManager, AnimationUtilities components
* [gsoc/layout-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/layout-components): BottomSheet, **CardView** components
* [gsoc/navigation-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/navigation-components): BottomNavigation, TabLayout components
* [gsoc/ui-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/ui-components): Fab, Snackbar, RadioButton components
* [gsoc/progress-components](https://github.com/Kodular/appinventor-sources/tree/gsoc/progress-components): CircularProgress, LinearProgressbar components

_**This listing is not yet complete**_

 ### Better behavior for unimplemented components
Currently, when an Android-only component is added to a project and loaded into the iOS Companion, the app just crashes. We would like our iOS Companion to be able to detect that it is trying to load an unimplemented component and present the user with useful information about it. We would also like the app to run if it is possible without the unimplemented component.

  **Technical Difficulty:** Medium

  **Estimated Time:** 175 

  **Knowledge Prerequisite:** Swift

  **Potential Mentors:** Evan Patton, Susan Lane



### Assets Library

**Brief Explanation:** Allow users to upload sets of assets to be imported easily into different projects.

**Expected Results:** A working extension that performs a useful task that can be loaded into App Inventor.

**Knowledge Prerequisites:** JavaScript and Scheme required, Java knowledge a plus

**Technical Difficulty**: Medium

**Estimated Time:** 175 hours

**Potential Mentors:** Evan Patton or Jeff Schiller

### Extensions Library

**Brief Explanation:** We have the ability to add external extensions to App Inventor. We would like to host a library of potential extensions that people might want to add to their projects. This might include extensions that use Bluetooth Low Energy to interface with the Internet of Things. Remote sensors, Arduino’s or other external devices that someone might want to interact with from their phone or tablet.

**Knowledge Prerequisite:** Java and JavaScript

**Technical Difficulty:** Medium

**Estimated Time:** 140 hours of development with some time for user acceptance testing

**Potential Mentors:** Jeff Schiller or Evan Patton

