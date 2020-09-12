Welcome to the DLEAMSE wiki!

# 1 Introduction
A Deep LEArning-based Mass Spectra Embedder for spectral similarity scoring. DLEAMSE (based on Siamese Network) is trained and tested with a larger dataset from PRIDE Cluster. The repository stores the encoder and embedder scripts of DLEAMSE to encode and embed spectra.
## 1.1 DLEAMSE
balabala
## 1.2 mslookup
The mslookup is a tool developed using the DLEAMSE model and algorithm and faiss database to encode, index and search previously identified/unidentified spectra in public repositories.
# 2 Usage
Mslookup is a command line tool. Installed DLEAMSE and using terminal to run it.
## 2.1 Encode and Embed spectra
Encoding and embedding MS files (support MGF/mzML/JSON format).
### 2.1.1 Encode spectra files
**Parameters description:**

input_file(-i): The MS File (supported: mzML, MGF, JSON) to encode and embed spectra. MGF/mzML/JSON, the three file format as input file format. 

ref_spectra(-r): 500 reference spectra file(MGF), as usual, the option is default.

model(-m): Embedder model file, the option is default.

project_accession(-p): Accesssion of your project.

**Outputs description:**

Embedded file: The file is a binary file that has been coded by the program. The file name format is: input file name +”_embedded.txt”, such as input file name is TestSpectrum.json, the embedded file name is TestSpectrum _embedded.txt.

Ids_usi file: The file saves the ID and usi of the encoded spectrum. File format is: input file name +”_ids_usi.txt”, e.g. input file is TestSpectrum.json, ids_usi file is: TestSpectrum_ids_uis.txt.

**Example:**

`python mslookup.py embed-ms-file -i testdata/PXD003552_61576_ArchiveSpectrum.json`
### 2.1.2 Create index files
After encoding and embedding the MS file, if you need to make the MS file into a spectral library, you need to use the make-index command to build an index for the spectral library.

**Parameters description:**

database_ids_usi_file (-d): Input database ids file which is named database_ids_usi.csv. 

embedded_spectra_path (-e): Path of embedded spectra file, the files end with "-embedded.txt" would be used to create index file.

output (-o): The path of output index file.

**Outputs description:**

Index file: The file is a binary index file, it is spectral library index and file name ends with “.index”.

Index csv file and index ids_usi file: Human readable spectral library index file. They are CSV file.

**Example:**

`python mslookup.py make-index -d testdata/db_ids_usi.csv -e testdata/ -o testdata/db.index`
### 2.2 Merge index files 
**Parameters description:**

input_indexes: spectra library indexes.

output: new spectral library index.

**Example:**

`python mslookup.py merge-indexes testdata /*.index testdata /db_1.index`
## 2.3 Range Search
Range Search query 32D spectra vectors against spectra library's index file, Default lower_threshold is 0 and upper_threshold is 0.07.
### 2.3.1 Range-search
**Parameters description:**

index_file(-i): spectral library index file generated in “create index files” step and the file name ends with “.index”.

index_ids_usi_file(-u): human readable spectral library index file. It also generated in “create index file” step and the file name ends with “_ids_usi.csv”.

embedded_spectra(-e): embedded spectra to be search, which generated in “encode spectra files” step and the file name ends with “_embedded.txt”. Note that there are two types input MS File (supported: mzML, MGF, JSON), one file is used to be searched, and other is used to create index files, i.e. spectral library index file. Whether query file or library file, they need to execute “encode spectra files” step.

lower_threshold(-lt): lower radius for range search. Usually, the option is default.

upper_threshold(-ut): upper radius for range search. Usually, the option has a default value.

nprobe(-n): faiss index nprobe. Usually, the option has a default value.

output(-o): output file of range search result.

**Outputs description:**

Range search result file: The file contains the results of spectrum range search.

**Example:**

In this case, lower_threshold and upper_threshold of range searching are default values, lower_threshold(-lt)=0, upper_threshold(-ut)=0.07.

`python mslookup.py range-search -i testdata/db.index -u testdata/db_ids_usi.csv -e testdata/query_embedded.txt -o testdata/minor.json`

In this case, lower_threshold(-lt)=0.01, and upper_threshold(-ut) is set to default value 0.07.

`python mslookup.py range-search -i testdata/db.index -u testdata/db_ids_usi.csv -e testdata/query_embedded.txt -lt 0.01 -o testdata/minor.json`

In this case, lower_threshold(-lt)=0.01, and upper_threshold(-ut) = 0.05.

`python mslookup.py range-search -i testdata/db.index -u testdata/db_ids_usi.csv -e testdata/query_embedded.txt -lt 0.01 -ut 0.05 -o testdata/minor.json`

### 2.3.2 auto range-search
We have improved the workflow of mslookup tool to make the use of mslookup more convenient. auto-range-search is also a range-search command, the difference is that it no longer requires the user to encode and embed the spectrum file to be searched. But it still needs to encode and embed the spectrum file when building the spectrum library.

**Parameters description:**

model(-m): embedder model file, the option is default.

ref_spectra(-r): 500 reference spectra file(MGF), as usual, the option is default.

project_accession(-p): accession of your project.

index_file(-i): spectral library index file generated in “create index files” step and the file name ends with “.index”.

index_ids_usi_file(-u): human readable spectral library index file. It also generated in “create index file” step and the file name ends with “_ids_usi.csv”.

query_spectra(-e): the MS File (supported: mzML, MGF, JSON) is used to be searched. The difference form range-search is that this command skips “encode spectra files” step of file used for querying.

lower_threshold(-lt): lower radius for range search. Usually, the option is default.

upper_threshold(-ut): upper radius for range search. Usually, the option has a default value.

nprobe(-n): faiss index nprobe. Usually, the option has a default value.

output(-o): output file of range search result.

**Outputs description:**

Range search result file: The file contains the results of spectrum range search.

**Example:**

`python mslookup.py auto-range-search -i testdata/db.index -u testdata/db_ids_usi.csv -e testdata/query.json -lt 0.0 -ut 0.099 -o testdata/autosearch.json`
### 2.3.3 one-stop range-search
One-click range-search, the user only needs to enter the MS file used to build the spectral library and the MS file used for query to get the result.

**Parameters description:**

model(-m): embedder model file, the option is default.

ref_spectra(-r): 500 reference spectra file(MGF), as usual, the option is default.

project_accession(-p): accession of your project.

database_ids_usi_file(-d): input database ids file which is named database_ids_usi.csv
outputdb(-odb): path of spectral library index file.

index_file(-i): spectral library index file generated in “create index files” step and the file name ends with “.index”.

index_ids_usi_file(-u): human readable spectral library index file. It also generated in “create index file” step and the file name ends with “_ids_usi.csv”.

query_spectra(-e): the MS File (supported: mzML, MGF, JSON) is used to be searched. The difference form range-search is that this command skips “encode spectra files” step of file used for querying.

library_spectra(-ls): input MS File (supported: mzML, MGF, JSON) to create spectral library.

lower_threshold(-lt): lower radius for range search. Usually, the option is default.

upper_threshold(-ut): upper radius for range search. Usually, the option has a default value.

nprobe(-n): faiss index nprobe. Usually, the option has a default value.

output(-o): output file of range search result.

**Outputs description:**

Range search result file: The file contains the results of spectrum range search.

**Example:**

`python mslookup.py onestop-range-search -d testdata/db.csv -odb testdata/db.index -ls testdata/PXD015890_114263_ArchiveSpectrum.json -e testdata/query.json -lt 0.0 -ut 0.099 -o testdata/onestopsearch.json`




