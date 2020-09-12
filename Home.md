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

