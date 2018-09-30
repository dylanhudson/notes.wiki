# Xcode/CLT 
When upgrading, some times the xcode CLT path is damaged(?) and invalid active developer path errors appear.  use  "xcode-select --reset" to fix. 

# Steinberg VST3 SDK <br> 
Unzip the SDK  <br>
cd into VST_SDK  <br>
cd into VST3_SDK  <br>
mkdir build  <br>
cd into build  <br>
run: cmake .. -G "Xcode"  <br>