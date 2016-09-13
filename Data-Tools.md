[[File Compare]]
Diff:
grep -F -x -f file1 file2 > common  
grep -v -F -x -f common file1 > file1.only
grep -v -F -x -f common file2 > file2.only

join -v 1 -1 1 -2 1 list-1.sorted.txt list-2.sorted.txt

