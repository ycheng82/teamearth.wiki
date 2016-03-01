# CSC 621/821 Final Project Proposal
 
## Project Name
### Head CT Image Evaluation Using Non-rigid Registration with Thirion’s Demons Algorithm & 3D Watersheds Segmentation and Fusion Method
  
 

#### TEAM EARTH
#### Ye Cheng*
#### Dusan Cvetkovic*
#### Ellison Chan
#### Hin Lok Chan
#### Bryan Chen
#### Thomas Mei 
##### *project lead

### Goal
* We are going to use Non-rigid registration with Thirion’s demons algorithm to align two images from head CT scan.
* We are going to apply 3D Watersheds segmentation and fusion method to extract different regions of the aligned image.
* We are going to perform quantification and evaluate the difference between two aligned and segmented images.
* We are going to compute different metrics to evaluate the performance of these two algorithms.
* We are going to design and implement a simple GUI for manipulating the metrics and viewing the corresponding changes (if time allows).

###Data
####We plan to use Head-Neck Cetuximab-Demo CT images from NIH NBIA Database for our project. Two medical images (head CT scan) from the same patient taken at different dates (for example, baseline and 4 month after baseline) will be used here. Multiple patients will be included in this project.
###Algorithms
####We propose to use the ITK Registration Framework to implement the following algorithms for our project.

* Non-rigid registration with Thirion’s demons algorithm 
* 3D Watersheds segmentation and fusion method

###Metric
####Since the evaluation of a metric can be very expensive in computing time. We plan to evaluate the performance of the algorithms using the following two approach:
####Pick one metric from the following as a starting point. If we have time, we are going to evaluate more metrics to see which one fits best.

* Registration
    * Mean Squares
    * Normalized Correlation
    * Pattern Intensity
    * Mutual Information
* Segmentation
    * Accuracy
    * Precision
    * Efficiency

####Register first reduced resolution versions of the target and reference objects. This will be used as a starting point for a second registration process performed in progressively higher resolution objects.
###Code Repository
####We have created our code repository on git https://github.com/ycheng82/teamearth.
###IDE
####We plan to use Microsoft Visual Studio as our C++ IDE. Dusan will use XCode at first (we will have only the source folder in code repository), and if some major problems occurs, he will migrate to VS via virtual machine.
###Division of Labor
####We plan to divide labor by tasks and the corresponding people are listed here:
* Image registration team: Ye Cheng*, Hin Lok Chan
* Image segmentation team: Dusan Cvetkovic*, Thomas Mei
* Data visualization/quantization team: Bryan Chen, Ellison Chan
* GUI will be implemented as time allows, therefore it is not assigned for now

####Project leads (*) will facilitate each team for designing the technical solution, dividing the labor, and planning overall execution.
###Meeting Schedule
####We plan to have a face to face meeting at least once a week (Tuesday 3:30 to 4:00 PM) to help each other, discuss issues and problems. In addition to that, we will also have online meeting (using hangouts or skype) if it is needed.
###Milestones

####Timeline & Tasks
* Install ITK, VTK and FLTK. Test helloworld example
    * February 16th - February 23th
* Setup project goal, write project proposal and assign tasks
    * February 23th - February 29th
* Prepare image (read image, preprocessing image), each team prepares and studies library that will be used to implement the corresponding algorithm
    * March 1st - March 7th
* Each team setup the framework and tests the algorithm and library
    * March 8th - March 21th
* Combine the framework (codes) to test as an entire project
    * March 22th - March 28th
* Adjust metrics, test using more images and debug
    * March 29th - April 11th
* Implement GUI
    * April 12th - April 25th
* Prepare for presentation
    * April 26th - May 10th
