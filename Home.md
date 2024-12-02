Welcome to the pathway wiki!



https://www.uniprot.org/uniprot/Q04944.fasta
にアクセスすると、アミノ酸配列をFASTA形式で得ることができる。
ちなみにURL
https://rest.uniprot.org/uniprotkb/Q04944.fasta

```bash
$ for i in $(c ../pathway.tsv l cut -f1 l sort l uniq); do curl -SsfLOR https://rest.uniprot.org/uniprotkb/${i}.fasta; done 2> ../fasta.err &
```
([UniProt Help](https://www.uniprot.org/help/api_retrieve_entries))
