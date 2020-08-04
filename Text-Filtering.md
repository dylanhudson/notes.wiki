# bash script to filter out regexs and hash names 
~~~~
#!/bin/bash
### this script filters text by whether each line contains one of
### 2 separate substrings, and allows different treatment of each.  
input=$1 #use first command line arg as input file
output=$2 #and the second CLA for output
echo $input
echo $output
keyword1="regex"
keyword2="HashInfo"
while read -r line; do
  #1st case prints a new, full blank line,  then extracted substring from quotes
  case "$line" in
    *"$keyword1"*)
      extract=$(echo "$line" | grep -o "'.*'")
      ext_out="\n$extract"
      echo -e $ext_out >> $output
      ;;
  esac
  #2nd case prints each substring on a newline below the previous case 1
  case "$line" in
    *"$keyword2"*)
    extract_name=$(echo "$line" | grep -o "'.*'")
    ext_out_name="$extract_name"
    echo $ext_out_name >> $output
    ;;
  esac


done <"$input"
~~~~

## sed commands
gsed -e "s/[[:space:]]\+/ /g"  // remove all whitespace and replace with single space (or char of choice)
use -i for in place

to prepend headers to large file: gsed -i '1s;^;email:password\n;' filename.ext

capture group syntax: gsed -rn 's/^.*(group1)(group2).*$/\1 \2/p'
-r enables extended regex syntax, -n silences output except for the capture groups indicated by /p'

## regex for filter valid emails from email:password formatted lists
egrep '^[^@].*[^\.]@{1}[a-zA-Z0-9\-]+\.[a-zA-Z\.]+:.+$' 

## for md5s only
 egrep -v '^.*@.*:[a-z0-9]{31,}$'


## filter out invalid byte sequences / normalize to unicode
iconv -f utf-8 -t utf-8 -c filename.txt > newfile.txt

## capture only desired fields from non-normalized columns
sed 's/^\(.*:\).*;\(.*\)/\1\2/'

## reverse or re-organize columns
awk -F ":" '{ t=$1 ; $1=$2; $2=t; print }' infile > outfile

## Genomics Commands
cat RAW_GENE_FILE | sed -n -e 's/^.*\(..........[INDEL PATTERN]...........\).*$/\1/p' | grep --color=always [INDEL PATTERN]

## Base 64 conversion-
base 64 to hex (common) : echo 234292h2i34== | base64 --decode | od -t x8 -An | sed 's/\s//g' 