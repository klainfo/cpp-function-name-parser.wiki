Welcome to the cpp-function-name-parser wiki!



 awk -v re='return' '/^[[:alpha:]]/{f=FNR"-"$0} $0~re{printf "%s\n%d:%s\n",f,FNR,$0; f="" }'  <cppfile>