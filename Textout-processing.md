An output of list of the files with one file per line, without extenstion

`ls -1SX --file-type |grep .exe | cut -d "." -f 1`
