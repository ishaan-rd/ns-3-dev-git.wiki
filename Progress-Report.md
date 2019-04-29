# Week 1

## March 18, 2019
* Cloned the AQM-eval-suite version of ns3-dev from GitHub and built it.
* Ran an example with AQM-eval-suite successfully (aggressive-transport-sender.cc)
* Couldn’t run --name=All (i.e., all the examples) on AQM-eval-suite because it was taking a lot of time.

## March 19, 2019
* Tried the addAQM method in aggressive-transport-sender.cc by adding FqCoDel and FIFO AQMs. The results showed up in the data part of the aggressive-transport-sender folder in the aqm-eval-output folder but graph plotting was taking a lot of time so had to stop.
* Tried to use the RemoveAqm method but it wasn’t present in aqm-eval-suite-module.h file which was imported in all the examples. The only place that mentioned of the RemoveAqm method is the aqm-eval-suite-runner.cc file in the examples folder.

## March 20, 2019
* We read the aqm-eval-suite-runner.cc file and tried to understand the code. We realized how to use the RemoveAqm method which was present in the file. We were able to successfully remove “Pie” AQM from the results of running LbeTransportSender example using the RemoveAqm method.
* We read the documentation of AQM-eval-suite present in src/aqm-eval-suite/doc/ and found that it is up to date except for the explanation of RemoveAqm method which needs to be included.

## March 23, 2019
* Added FifoQueueDisc to the list of AQMs in aqm-eval-suite-helper.cc and incremented number of AQMs. Ran LbeTransportSender to check if Fifo results show up but it didn’t. Realized that in the data folder of aqm-eval-output, the aqm-result.dat file, ellipse.dat, gnu-goodput, and gnu-delay files were not being generated for FifoQueueDisc. The same behavior was seen when FifoQueueDisc was added using the addAQM method.

## March 24, 2019
* Found that aqm-eval-suite-runner.cc in examples folder also has a list of AQMs mentioned and that changing the AQMs array in aqm-eval-suite-helper alone does not help. Upon adding Fifo to the list of AQMs in aqm-eval-suite-runner.cc the 4 missing files in the data folder and the graphs showed up.
* Found a line in ellipsemaker python file in utils folder - line 18, containing qdisc_label with all original AQMs hardcoded in that label. Added Fifo to that list.
* Also found out that after using RemoveAqm method, some files (of the AQM being removed) generated before this method is called are left undeleted in the data folder of output. Find out how to run RemoveAqm from the command line directly.

# Week 2
* We found that the list of AQMs (m_AQM) in aqm-eval-suite-helper.cc is a private member of the class ns3::ScenarioImpl. In order to make the list of AQMs consistent across both files aqm-eval-suite-helper.cc and aqm-eval-suite-runner.cc, we tried to create a friend function in ScenarioImpl class that can access the m_AQM list. We found out that ScenarioImpl class is an abstract class and no object of it could be created to access the list of AQMs - m_AQM. This meant that creating a friend class would also not work for the same reason stated above.
* Next, we tried to create a class in aqm-eval-suite-runner.cc that inherits the class ScenarioImpl. We found out that there is an abstract function in ScenarioImpl
```cpp
virtual EvaluationTopology CreateScenario (std::string aqm, bool isBql) = 0;
```
There is no way to define this function in the aqm-eval-suite-runner.cc file so we did not proceed with this approach either.

# Week 3
* We created a new file aqm-list-helper.h in the helper folder of aqm-eval-suite and created a list (vector) of AQMs and defined the RemoveAQM and addAQM methods in that file. We imported this file to aqm-eval-suite-helper.cc and aqm-eval-suite-runner.cc and tried to run the code. The output with addAQM did not work and because of still having discrepancies between value of nAQM in aqm-eval-suite-runner.cc and aqm-eval-suite-helper.cc. We also got the following error:
```
*** Error in `/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug': free(): invalid pointer: 0x0000000000844420 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x777e5)[0x7fad2be637e5]
/lib/x86_64-linux-gnu/libc.so.6(+0x8037a)[0x7fad2be6c37a]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x4c)[0x7fad2be7053c]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug(_ZSt8_DestroyINSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEEvPT_+0x18)[0x4144f3]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug(_ZNSt12_Destroy_auxILb0EE9__destroyIPNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEEEvT_S9_+0x2e)[0x413687]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug(_ZSt8_DestroyIPNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEEvT_S7_+0x23)[0x412741]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug(_ZSt8_DestroyIPNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEES5_EvT_S7_RSaIT0_E+0x27)[0x411959]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug(_ZNSt6vectorINSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEESaIS5_EED1Ev+0x35)[0x410d03]
/lib/x86_64-linux-gnu/libc.so.6(__cxa_finalize+0x9a)[0x7fad2be2636a]
/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-aqm-eval-suite-debug.so(+0x33993)[0x7fad2f9f8993]
======= Memory map: ========
00400000-0041a000 r-xp 00000000 08:04 2756236                            /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug
00619000-0061a000 r--p 00019000 08:04 2756236                            /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug
0061a000-0061b000 rw-p 0001a000 08:04 2756236                            /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug
0081e000-008bf000 rw-p 00000000 00:00 0                                  [heap]
7fad24000000-7fad24021000 rw-p 00000000 00:00 0 
7fad24021000-7fad28000000 ---p 00000000 00:00 0 
7fad2bdec000-7fad2bfac000 r-xp 00000000 08:04 12194401                   /lib/x86_64-linux-gnu/libc-2.23.so
7fad2bfac000-7fad2c1ac000 ---p 001c0000 08:04 12194401                   /lib/x86_64-linux-gnu/libc-2.23.so
7fad2c1ac000-7fad2c1b0000 r--p 001c0000 08:04 12194401                   /lib/x86_64-linux-gnu/libc-2.23.so
7fad2c1b0000-7fad2c1b2000 rw-p 001c4000 08:04 12194401                   /lib/x86_64-linux-gnu/libc-2.23.so
7fad2c1b2000-7fad2c1b6000 rw-p 00000000 00:00 0 
7fad2c1b6000-7fad2c1ce000 r-xp 00000000 08:04 12194547                   /lib/x86_64-linux-gnu/libpthread-2.23.so
7fad2c1ce000-7fad2c3cd000 ---p 00018000 08:04 12194547                   /lib/x86_64-linux-gnu/libpthread-2.23.so
7fad2c3cd000-7fad2c3ce000 r--p 00017000 08:04 12194547                   /lib/x86_64-linux-gnu/libpthread-2.23.so
7fad2c3ce000-7fad2c3cf000 rw-p 00018000 08:04 12194547                   /lib/x86_64-linux-gnu/libpthread-2.23.so
7fad2c3cf000-7fad2c3d3000 rw-p 00000000 00:00 0 
7fad2c3d3000-7fad2c3e9000 r-xp 00000000 08:04 12194439                   /lib/x86_64-linux-gnu/libgcc_s.so.1
7fad2c3e9000-7fad2c5e8000 ---p 00016000 08:04 12194439                   /lib/x86_64-linux-gnu/libgcc_s.so.1
7fad2c5e8000-7fad2c5e9000 rw-p 00015000 08:04 12194439                   /lib/x86_64-linux-gnu/libgcc_s.so.1
7fad2c5e9000-7fad2c6f1000 r-xp 00000000 08:04 12194471                   /lib/x86_64-linux-gnu/libm-2.23.so
7fad2c6f1000-7fad2c8f0000 ---p 00108000 08:04 12194471                   /lib/x86_64-linux-gnu/libm-2.23.so
7fad2c8f0000-7fad2c8f1000 r--p 00107000 08:04 12194471                   /lib/x86_64-linux-gnu/libm-2.23.so
7fad2c8f1000-7fad2c8f2000 rw-p 00108000 08:04 12194471                   /lib/x86_64-linux-gnu/libm-2.23.so
7fad2c8f2000-7fad2ca64000 r-xp 00000000 08:04 4465772                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7fad2ca64000-7fad2cc64000 ---p 00172000 08:04 4465772                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7fad2cc64000-7fad2cc6e000 r--p 00172000 08:04 4465772                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7fad2cc6e000-7fad2cc70000 rw-p 0017c000 08:04 4465772                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.21
7fad2cc70000-7fad2cc74000 rw-p 00000000 00:00 0 
7fad2cc74000-7fad2cc7b000 r-xp 00000000 08:04 12194555                   /lib/x86_64-linux-gnu/librt-2.23.so
7fad2cc7b000-7fad2ce7a000 ---p 00007000 08:04 12194555                   /lib/x86_64-linux-gnu/librt-2.23.so
7fad2ce7a000-7fad2ce7b000 r--p 00006000 08:04 12194555                   /lib/x86_64-linux-gnu/librt-2.23.so
7fad2ce7b000-7fad2ce7c000 rw-p 00007000 08:04 12194555                   /lib/x86_64-linux-gnu/librt-2.23.so
7fad2ce7c000-7fad2d09c000 r-xp 00000000 08:04 2754933                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-core-debug.so
7fad2d09c000-7fad2d29c000 ---p 00220000 08:04 2754933                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-core-debug.so
7fad2d29c000-7fad2d2a1000 r--p 00220000 08:04 2754933                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-core-debug.so
7fad2d2a1000-7fad2d2aa000 rw-p 00225000 08:04 2754933                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-core-debug.so
7fad2d2aa000-7fad2d2b3000 rw-p 00000000 00:00 0 
7fad2d2b3000-7fad2d3b0000 r-xp 00000000 08:04 2754944                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-stats-debug.so
7fad2d3b0000-7fad2d5af000 ---p 000fd000 08:04 2754944                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-stats-debug.so
7fad2d5af000-7fad2d5b2000 r--p 000fc000 08:04 2754944                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-stats-debug.so
7fad2d5b2000-7fad2d5b7000 rw-p 000ff000 08:04 2754944                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-stats-debug.so
7fad2d5b7000-7fad2d5b8000 rw-p 00000000 00:00 0 
7fad2d5b8000-7fad2d86e000 r-xp 00000000 08:04 2755014                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-network-debug.so
7fad2d86e000-7fad2da6e000 ---p 002b6000 08:04 2755014                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-network-debug.so
7fad2da6e000-7fad2da75000 r--p 002b6000 08:04 2755014                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-network-debug.so
7fad2da75000-7fad2da80000 rw-p 002bd000 08:04 2755014                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-network-debug.so
7fad2da80000-7fad2da82000 rw-p 00000000 00:00 0 
7fad2da82000-7fad2db6c000 r-xp 00000000 08:04 2755040                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mobility-debug.so
7fad2db6c000-7fad2dd6c000 ---p 000ea000 08:04 2755040                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mobility-debug.so
7fad2dd6c000-7fad2dd70000 r--p 000ea000 08:04 2755040                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mobility-debug.so
7fad2dd70000-7fad2dd74000 rw-p 000ee000 08:04 2755040                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mobility-debug.so
7fad2dd74000-7fad2dd75000 rw-p 00000000 00:00 0 
7fad2dd75000-7fad2dd9d000 r-xp 00000000 08:04 2755203                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-config-store-debug.so
7fad2dd9d000-7fad2df9d000 ---p 00028000 08:04 2755203                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-config-store-debug.so
7fad2df9d000-7fad2df9e000 r--p 00028000 08:04 2755203                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-config-store-debug.so
7fad2df9e000-7fad2df9f000 rw-p 00029000 08:04 2755203                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-config-store-debug.so
7fad2df9f000-7fad2e0fd000 r-xp 00000000 08:04 2755082                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-traffic-control-debug.so
7fad2e0fd000-7fad2e2fc000 ---p 0015e000 08:04 2755082                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-traffic-control-debug.so
7fad2e2fc000-7fad2e300000 r--p 0015d000 08:04 2755082                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-traffic-control-debug.so
7fad2e300000-7fad2e306000 rw-p 00161000 08:04 2755082                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-traffic-control-debug.so
7fad2e306000-7fad2e307000 rw-p 00000000 00:00 0 
7fad2e307000-7fad2e34f000 r-xp 00000000 08:04 2755042                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mpi-debug.so
7fad2e34f000-7fad2e54f000 ---p 00048000 08:04 2755042                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mpi-debug.so
7fad2e54f000-7fad2e550000 r--p 00048000 08:04 2755042                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mpi-debug.so
7fad2e550000-7fad2e552000 rw-p 00049000 08:04 2755042                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-mpi-debug.so
7fad2e552000-7fad2e5c8000 r-xp 00000000 08:04 2755483                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-debug.so
7fad2e5c8000-7fad2e7c8000 ---p 00076000 08:04 2755483                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-debug.so
7fad2e7c8000-7fad2e7ca000 r--p 00076000 08:04 2755483                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-debug.so
7fad2e7ca000-7fad2e7cc000 rw-p 00078000 08:04 2755483                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-debug.so
7fad2e7cc000-7fad2e7cd000 rw-p 00000000 00:00 0 
7fad2e7cd000-7fad2e808000 r-xp 00000000 08:04 2755045                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-bridge-debug.so
7fad2e808000-7fad2ea07000 ---p 0003b000 08:04 2755045                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-bridge-debug.so
7fad2ea07000-7fad2ea08000 r--p 0003a000 08:04 2755045                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-bridge-debug.so
7fad2ea08000-7fad2ea0a000 rw-p 0003b000 08:04 2755045                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-bridge-debug.so
7fad2ea0a000-7fad2f1c9000 r-xp 00000000 08:04 2755306                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-internet-debug.so
7fad2f1c9000-7fad2f3c9000 ---p 007bf000 08:04 2755306                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-internet-debug.so
7fad2f3c9000-7fad2f3d9000 r--p 007bf000 08:04 2755306                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-internet-debug.so
7fad2f3d9000-7fad2f3f5000 rw-p 007cf000 08:04 2755306                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-internet-debug.so
7fad2f3f5000-7fad2f3f9000 rw-p 00000000 00:00 0 
7fad2f3f9000-7fad2f426000 r-xp 00000000 08:04 2755886                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-layout-debug.so
7fad2f426000-7fad2f625000 ---p 0002d000 08:04 2755886                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-layout-debug.so
7fad2f625000-7fad2f626000 r--p 0002c000 08:04 2755886                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-layout-debug.so
7fad2f626000-7fad2f628000 rw-p 0002d000 08:04 2755886                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-point-to-point-layout-debug.so
7fad2f628000-7fad2f7b9000 r-xp 00000000 08:04 2755458                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-applications-debug.so
7fad2f7b9000-7fad2f9b9000 ---p 00191000 08:04 2755458                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-applications-debug.so
7fad2f9b9000-7fad2f9be000 r--p 00191000 08:04 2755458                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-applications-debug.so
7fad2f9be000-7fad2f9c4000 rw-p 00196000 08:04 2755458                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-applications-debug.so
7fad2f9c4000-7fad2f9c5000 rw-p 00000000 00:00 0 
7fad2f9c5000-7fad2fa22000 r-xp 00000000 08:04 2756105                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-aqm-eval-suite-debug.so
7fad2fa22000-7fad2fc22000 ---p 0005d000 08:04 2756105                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-aqm-eval-suite-debug.so
7fad2fc22000-7fad2fc23000 r--p 0005d000 08:04 2756105                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-aqm-eval-suite-debug.so
7fad2fc23000-7fad2fc26000 rw-p 0005e000 08:04 2756105                    /home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/lib/libns3-dev-aqm-eval-suite-debug.so
7fad2fc26000-7fad2fc4c000 r-xp 00000000 08:04 12194373                   /lib/x86_64-linux-gnu/ld-2.23.so
7fad2fe1f000-7fad2fe2d000 rw-p 00000000 00:00 0 
7fad2fe45000-7fad2fe4b000 rw-p 00000000 00:00 0 
7fad2fe4b000-7fad2fe4c000 r--p 00025000 08:04 12194373                   /lib/x86_64-linux-gnu/ld-2.23.so
7fad2fe4c000-7fad2fe4d000 rw-p 00026000 08:04 12194373                   /lib/x86_64-linux-gnu/ld-2.23.so
7fad2fe4d000-7fad2fe4e000 rw-p 00000000 00:00 0 
7ffc72e77000-7ffc72e98000 rw-p 00000000 00:00 0                          [stack]
7ffc72f58000-7ffc72f5b000 r--p 00000000 00:00 0                          [vvar]
7ffc72f5b000-7ffc72f5d000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]
Command ['/home/ishaan/NITK/Projects/ACN/ns-3-dev-git/build/src/aqm-eval-suite/examples/ns3-dev-aqm-eval-suite-runner-debug', '--name=LbeTransportSender'] terminated with signal SIGIOT. Run it under a debugger to get more information (./waf --run <program> --command-template="gdb --args %s <args>").
```

We are not sure what this error corresponds to and are still working on finding the problem.