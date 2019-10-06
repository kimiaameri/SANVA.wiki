 ```bash
 sh significantGenes.sh
 ```
 - will produce the significant genes based on nCOP network model
##### this includes:
```bash
Rscript maincode.R 
Rscript StringPrepration.R 
python3 String-Mapping.py 
python3 STRINGNetworkInteractions.py 
#-----------------------------------nCOP
Rscript nCOPprepration.R              
./run_nCOP 
Rscript 
```
