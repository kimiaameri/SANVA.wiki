 ##### To identify compelling mutations across pathways, in this paper we use the PPI network from [String](https://string-db.org) repository.
String will provide the PPI network and then with the nCop network, the shortest pathways that can cover highest number of isolates can be identified. 
```bash
 sh significantGenes.sh
 ```
 - will produce the significant genes based on nCOP network model
#### This bash code includes:
```bash
Rscript maincode.R 
Rscript StringPrepration.R 
python3 String-Mapping.py 
python3 STRINGNetworkInteractions.py 
Rscript nCOPprepration.R              
./run_nCOP 
Rscript output_prepration.R
```