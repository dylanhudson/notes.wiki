Formatting:

john likes <user>:<hash>, or pwdump is ok too
or 1 hash per line.

hashcat prefers 1 hash per line, nothing else. 



Commands
              
./hashcat -m <mode number> <pw file> <dict> --session <session name> -o <output file> -O 
-O (capital o) limits password length to <32, greatly reducing duration.
