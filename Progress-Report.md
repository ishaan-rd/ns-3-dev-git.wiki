# Progress Report

# Week 1

## March 18, 2019
* Cloned the AQM-eval-suite version of ns3-dev from GitHub and built it.
* Ran an example with AQM-eval-suite successfully (aggressive-transport-sender.cc)
* Couldn’t run --name=All (i.e., all the examples) on AQM-eval-suite because it was taking a lot of time.

## March 19, 2019
* Tried the addAQM method in aggressive-transport-sender.cc by adding FqCoDel and fifo AQMs. The results showed up in the data part of the aggressive-transport-sender folder in aqm-eval-output folder but graph plotting was taking a lot of time so had to stop.
* Tried to use the RemoveAqm method but it wasn’t present in aqm-eval-suite-module.h file which was imported in all the examples. The only place that mentioned of the RemoveAqm method is aqm-eval-suite-runner.cc file in the examples folder.

## March 20, 2019
* We read the aqm-eval-suite-runner.cc file and tried to understand the code. We realised how to use the RemoveAqm method which was present in the file. We were able to successfully remove “Pie” AQM from the results of running LbeTransportSender example using the RemoveAqm method.
* We read the documentation of AQM-eval-suite present in src/aqm-eval-suite/doc/ and found that it is up to date except for the explanation of RemoveAqm method which needs to be included.

## March 23, 2019
* Added FifoQueueDisc to the list of AQMs in aqm-eval-suite-helper.cc and incremented number of AQMs. Ran LbeTransportSender to check if Fifo results show up but it didn’t. Realized that in the data folder of aqm-eval-output, the aqm-result.dat file, ellipse.dat, gnu-goodput and gnu-delay files were not being generated for FifoQueueDisc. The same behavior was seen when FifoQueueDisc was added using the addAQM method.

## March 24, 2019
* Found that aqm-eval-suite-runner.cc in examples folder also has a list of AQMs mentioned and that changing the AQMs array in aqm-eval-suite-helper alone does not help. Upon adding Fifo to the list of AQMs in aqm-eval-suite-runner.cc the 4 missing files in data folder and the graphs showed up.
* Found a line in ellipsemaker python file in utils folder - line 18, containing qdisc_label with all original AQMs hardcoded in that label. Added Fifo to that list.
* Also found out that after using RemoveAqm method, some files (of the AQM being removed) generated before this method is called are left undeleted in the data folder of output. Find out how to run RemoveAqm from the command line directly.

# Week 2