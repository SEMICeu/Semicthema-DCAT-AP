This branch is the branch in which the latest draft is configured. 
Changes should happen first in this branch, and then be published from here to the public publication environment.
When performing a release, the latest can be merged into the 3.0 branch and this branch is then updated to the correct release numbering.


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
| 3.0    | released version of DCAT-AP | y |
| hvd    | annex for HVD | y |
| 3.X-latest | the latest draft of DCAT-AP | y |


### TODO


## Examples
To create examples the order is best as follows:
 
   1. create a first draft of the application profile and use the toolchain to generate an initial context file
   2. copy the context file to the examples directory
   3. adjust and improve the context file to match the example story telling, ie. adding common prefixes, reduce the size to fit for purpose
   4. create from the jsonld representation the turtle representation. This can be done using the makefiles.
   
