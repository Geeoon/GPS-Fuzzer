# GPS Fuzzer
Fuzzes GPS receivers using hardware.  To be used for FPGAs.

The goal is to search for hardware vulnerabilities or potential hardware backdoors in chips.  
Currently, I am currently only planning on producing fuzzed LNAV messages.

The current idea I have for the fuzzer is to test for the following:
* Reserved bits set to unexpected values
* Invalid/impossible satellite position
* Satellite values that result in division by zero
* Satellite values that result in a determinant of zero

A GPS BPSK modulator would need to be created to test chips, but the actual code spreading and digital logic will be done entirely on the FPGA.  So the FPGA produces a series of chips, and those would get modulated by an RF front-end.  The RF output would be fed directly to a GPS module's antenna input.  The GPS module will also be directly attached to the FPGA (something like UART) so that the status of the module can be checked.  The FPGA will run a test case, then check if the GPS module is still functional.  This happens until all test cases are exhausted.  If the GPS module stops responding or emits an unexpected packet, the FPGA will flag the test case that caused it and send it over to a host computer.

I think it would be a good idea to use the FPGA as a digital front-end to a host-computer, where the host-computer is producing the test cases and sending the parameters to the FPGA.

```
+---------------+                      +------------+                 +------------+
|               | --TEST PARAMETERS--> |            | --GPS SIGNAL--> |            |
| HOST COMPUTER |                      |    FPGA    |                 | GPS MODULE |
|               | <-----PASS/FAIL----- |            | <---POSITION--- |            |
+---------------+                      +------------+                 +------------+
```
