# Troubleshooting

***
In a perfect world, everything would work the first time, every time. In the real world however, perfection is asymptotic, we can only approach it but never truly reach it. Thus, below are some troubleshooting tips to help get/keep it working if it ever starts to misbehave.

## RPM display is not updating while router is running.
If the RPM display does not change while the router is running, the most likely culprit is the Hall effect sensor mounted on the "Tach" board inside of the router. Its job is to detect the magnetic field from the four south pole magnets spinning with the motor armature. If we consider the signal path starting at the magnetic fields and ending at the micro-controller, we can determine key places to look for issues/faults. Naturally, we will want to start with the simplest places to check and finish with the most complicated. The signal path is as follows:

***
Rotating magnets -> Hall effect sensor -> Tach board connector -> Wiring harness -> Brain board connector -> PCB traces -> MicroController