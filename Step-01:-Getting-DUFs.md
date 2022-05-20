# Extract the items without functional information
```bash
grep "unknown" Ghirsutum_527_v2.1.annotation_info.txt > ~/project/DUF.txt
grep "Unknown" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
awk -F'\t' '$13 == ""' Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
grep "DUF" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
sort -u ~/project/DUF.txt > ~/project/DUF_unique.txt
```