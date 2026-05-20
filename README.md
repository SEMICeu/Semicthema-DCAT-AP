# Deployment instructions for ADMS
In ADMS there is a subsection containing a recommended use of the class Identifier.
This subsection is created as an application profile (a mini profile). 
A stripped output of that rendering is integrated in the ADMS Vocabulary.
To avoid doing major editorial changes the connection is made dynamic and rendered at runtime. 
The rendering steps are thus as follows:

1. render the mini-profile
2. go to the generated html page at uri.semic.eu-generated
3. rename the index.html file to identifier.html
4. cp the file identifier.html file to the ADMS Vocabulary at the uri.semic.eu-generated
5. remove the sections that are not relevant for the inclusion (one can inspect the existing file for those that are necessary or use git diff)
6. ensure that the file starts with a h2 header containing the title of the section 


# Disclaimer

The views expressed in this report are purely those of the Author(s) and may not, in any circumstances, be interpreted as stating an official position of the European Commission.

The European Commission does not guarantee the accuracy of the information included in this study, nor does it accept any responsibility for any use thereof.

Reference herein to any specific products, specifications, process, or service by trade name, trademark, manufacturer, or otherwise, does not necessarily constitute or imply its endorsement, recommendation, or favouring by the European Commission.

All care has been taken by the author to ensure that s/he has obtained, where necessary, permission to use any parts of manuscripts including illustrations, maps, and graphs, on which intellectual property rights already exist from the titular holder(s) of such rights or from her/his or their legal representative.



## Administrative information

### Tags
To refer to the available git tags to create a publication point from, see the "Releases" tab of this repo.


### Branches
The organisation and meaning of the git branches are documented in this table.


| Branch | Purpose | Active (y/n) |
| ------ | --------- | ---------------- | 
| main   | DCAT-AP profile 2.x | y |
| voc    | r5r namespace | y |
| 3.0    | new major release alignment with DCAT 3.0 | y |
| hvd    | annex for HVD | y |
| adms   | ADMS vocabulary (temporary hosted here) | y | 


### TODO
 [] integrate past guidelines in the text https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/solution/dcat-application-profile-implementation-guidelines.
