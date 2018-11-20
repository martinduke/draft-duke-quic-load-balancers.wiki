The first phase of QUIC-LB Interop will verify that we can implement the algorithms consistently given the spec.

# Workflow

Server implementations will make up their own algorithm parameters and generate a number of connection IDs. They will store both the parameters and the resulting CIDs in a .txt file.

LB implementations will configure themselves based on the provided parameters and verify that processing the CIDs generate the expected Server ID or modulus.

Server implementers can place their .txt files in a folder in this repository.

# File format

Configuration #1<br>
CID1 (e.g. 0x34348ad834kdfd - please pad zeros as necessary)<br>
CID2<br>
CID3<br>
...<br>
blank line<br>
Configuration #2<br>
CID1<br>
CID2<br>
CID3<br>