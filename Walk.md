Test walking through blockchain (w.o generating output), *450k* blocks.  
Testing platform: Fedora 34, Intel&reg; Core&trade; [i7-4790](https://ark.intel.com/content/www/us/en/ark/products/80806/intel-core-i7-4790-processor-8m-cache-up-to-4-00-ghz.html) CPU (4 x 3.6&hellip;4.0 GHz + HT), 32GB RAM, HDD.

bce2-0.0.4:

-e   | Time,s| RAM,MB| DB, GB| Comments
-----|------:|------:|------:|---------
none |  1340 |     4 | 0     | 
kcm  | 13496 | 21659 | 0     | 
kcm28|  1647 | 25739 | 0     | -t 28
tkm  |  7546 | 21659 | 0     | 
tkm28|  1785 | 25735 | 0     | -t 28
kcf  | 41088 |   132 | ?     | 
kcf28| 27359 |   132 | 22.70 | -t 28
tkf  | 12704 | 20500 | ?     | 
tkf28|  8088 | 20484 | 19.16 | -t 28
