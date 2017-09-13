# Install Java

Open Windows PowerShell and type:

` java -version`
If the message is similar to this one:

` java version "1.8.0_144"`
` Java(TM) SE Runtime Environment (build 1.8.0_144-b01)`
` Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)`

## Go to the next step. If Java is not installed, abort this testing!

# Get latest release

# Go to:

https://github.com/Franias/sb2/releases
and download the latest release.

# Run

>     java -cp soma-0.0.<RELEASE NUMBER>-SNAPSHOT.jar s2b.tst.soma.App
# Input 
## # Tests Cases
### Test Case 001
|Action|Expected|
| ------ | ------- |
|type '0' in first| |
|type '0' in second| SUM= 0,00|
(segue testes para completar)
### Test Case 002
|Action|Expected|
| ------ | ------- |
|type '0' in first| |
|type '1' in second|SUM= 1,00|
### Test Case 003
|Action|Expected|
| ------ | ------- |
|type '-10' in first| |
|type '0' in second| ERRO|
### Test Case 004
For tests with decimal numbers its necessary use ',' for Windowns in PT, our '.' for Windowns in EN.

|Action|Expected|
| ------ | ------- |
|type '0.5' in first| |
|type '0.5' in second| SUM= 0,00|
### Test Case 005
|Action|Expected|
| ------ | ------- |
|type '0' in first| |
|type '-10' in second| ERRO|