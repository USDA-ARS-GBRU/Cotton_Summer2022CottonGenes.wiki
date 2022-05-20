# Extract the items without functional information
```bash
# extract the entries with unknown in the name and append to a new file
grep "unknown" Ghirsutum_527_v2.1.annotation_info.txt > ~/project/DUF.txt
# extract those with Unknown and append to existing file
grep "Unknown" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# extract those that have no functional information in the last field
awk -F'\t' '$13 == ""' Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# also get those with DUF in the name
grep "DUF" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# sort the file and extract the unique entries (some will have unknown and DUF)
sort -u ~/project/DUF.txt > ~/project/DUF_unique.txt
```