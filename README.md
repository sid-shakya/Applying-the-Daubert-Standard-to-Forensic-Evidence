# \# Applying the Daubert Standard to Forensic Evidence

# 

# \## Objective

# 

# This lab showed how digital evidence is kept reliable enough for court. The Daubert standard asks whether a scientific method is testable and accurate. In this lab I collected files from a drive image, recorded the chain of custody, and created hash codes to prove the files were not changed. Then I checked those hashes with three tools (FTK Imager, Autopsy, and E3) to see whether they agreed. The work showed why hashing and documentation matter when evidence is challenged in court.

# 

# \## Skills Learned

# 

# \- Documenting a chain of custody, including who transferred evidence and where it is stored.

# \- Extracting evidence files and creating hash codes with FTK Imager.

# \- Verifying hash codes across multiple tools with Autopsy and E3.

# \- Comparing MD5, SHA-1, and SHA-256 hashes and explaining their differences.

# \- Running hash checks from the command line.

# \- Tracing deleted or renamed files back to their original names and file paths.

# 

# \## Tools Used

# 

# \- \*\*FTK Imager\*\* for extracting evidence files and generating hash codes.

# \- \*\*Autopsy\*\* for verifying hash values and reviewing file metadata.

# \- \*\*E3\*\* for producing and comparing hash values.

# \- \*\*Adobe Acrobat Reader\*\* for viewing the search warrant and the chain of custody form.

# \- \*\*Command line\*\* for checking hash values on the evidence drive image.

# 

# \## Steps

# 

# \### Part 1: Complete Chain of Custody Procedures

# 

# I opened the search warrant in Adobe Reader and then completed the chain of custody form. The form records each transfer of the evidence.

# 

# !\[Ref 1: Search warrant in Adobe Reader](images/ref1.png)

# 

# \*Ref 1: Contents of the search warrant.\*

# 

# !\[Ref 2: Completed chain of custody form](images/ref2.png)

# 

# \*Ref 2: Completed chain of custody form showing the transfer history.\*

# 

# \### Part 2: Extract Evidence Files and Create Hash Codes with FTK Imager

# 

# I extracted the evidence files with FTK Imager, which created a hash file for each one. I then checked each hash file's contents.

# 

# !\[Ref 3: Contents of the 0002665\_hash.csv file](images/ref3.png)

# 

# \*Ref 3: Hash values listed in the 0002665\_hash.csv file.\*

# 

# !\[Ref 4: Contents of the RecycleBinEvidence\_hash.csv file](images/ref4.png)

# 

# \*Ref 4: Hash values for the recycle bin evidence.\*

# 

# !\[Ref 5: Contents of the MyRussianMafiaBuddies\_hash.csv file](images/ref5.png)

# 

# \*Ref 5: Hash values for the MyRussianMafiaBuddies file.\*

# 

# !\[Ref 6: Contents of the Nice guys\_hash.csv file](images/ref6.png)

# 

# \*Ref 6: Hash values for the Nice Guys file.\*

# 

# \### Part 3: Verify Hash Codes with E3

# 

# I opened the same files in E3 and recorded their MD5 and SHA-1 values to compare with FTK Imager.

# 

# !\[Ref 7: MD5 and SHA-1 values for MyRussianMafiaBuddies.txt](images/ref7.png)

# 

# \*Ref 7: MD5 and SHA-1 values for the text file, as produced by E3.\*

# 

# !\[Ref 8: MD5 and SHA-1 values for Nice Guys.png](images/ref8.png)

# 

# \*Ref 8: MD5 and SHA-1 values for the image file, as produced by E3.\*

# 

# The hash values from E3 match the values from FTK Imager. The only difference is that E3 shows the hashes in capital letters, while FTK uses lowercase. Hash values are not case-sensitive, so the match still holds.

# 

# \### Part 4: Verify Hash Codes with FTK Imager and Autopsy

# 

# I exported a suspicious email file in FTK Imager and checked its contents and two hash values.

# 

# !\[Ref 9: Suspicious email file in the FTK Imager Display pane](images/ref9.png)

# 

# \*Ref 9: Contents of the suspicious email file.\*

# 

# !\[Ref 10: Two hash values for the suspicious email file](images/ref10.png)

# 

# \*Ref 10: Hash values for the suspicious email file.\*

# 

# I then checked the same .eml files in Autopsy. Both tools produced the same MD5 hash. FTK's second hash uses SHA-1, while Autopsy uses SHA-256.

# 

# !\[Ref 11: MD5 field in the Autopsy Result Viewer](images/ref11.png)

# 

# \*Ref 11: MD5 value shown in the Autopsy Result Viewer.\*

# 

# !\[Ref 12: MD5 value produced by E3](images/ref12.png)

# 

# \*Ref 12: MD5 value produced by E3 for the same file.\*

# 

# E3 produced the same MD5 hash as FTK and Autopsy. However, E3's output does not say which hash type it is, so it is the least helpful of the three for a court report.

# 

# \### Part 5: Verify Hash Codes on the Command Line

# 

# I ran a command to check the hash values for the Evidence\_drive1.001 file.

# 

# !\[Ref 13: Command-line hash values for Evidence\_drive1.001](images/ref13.png)

# 

# \*Ref 13: Hash values for the drive image, from the command line.\*

# 

# \### Part 6: Locate Additional Evidence

# 

# I matched three recovered files to their original names and paths on the drive:

# 

# \- \*\*$R354ELH.xlsx:\*\* `G:\\VIP Info21DrugSales.xlsx`

# \- \*\*$RBQEOTL.doc:\*\* `G:\\Students\\manual-testing-fresher-resume-1.doc`

# \- \*\*$RX3177E.pdf:\*\* `G:\\Work Doc\\hr letter for visa.pdf`

