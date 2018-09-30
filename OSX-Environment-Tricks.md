# Xcode/CLT 
When upgrading, some times the xcode CLT path is damaged(?) and invalid active developer path errors appear.  use  "xcode-select --reset" to fix. 

# Steinberg VST3 SDK . 
Unzip the SDK . 
cd into VST_SDK . 
cd into VST3_SDK . 
mkdir build . 
cd into build . 
run: cmake .. -G "Xcode" . 