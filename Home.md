### アラインメントの例
465.619.332.675
とかは、リファインの例にならないだろうか。

### 各パスウェイのメンバーの取得
`pathway.txt`にもメンバーが列挙されているが、Pathwayが文字列で表されていて、IDになっていない。

IDを知るために、`pathlist.txt`を見に行っても、これが不完全でIDが分からないことがある。

結局、タンパク質のリストは、SPARQLで取るのが良い。

`list.rq`
```sparql
PREFIX up: <http://purl.uniprot.org/core/>

SELECT ?pathway ?uniprot
WHERE {
  ?uniprot a up:Protein ;
    up:reviewed true ;
    up:annotation [
        a up:Pathway_Annotation ;
        rdfs:seeAlso ?pathway
    ] .
}
```
これで、パスウェイのIDと、そのメンバーが得られる。


### アミノ酸配列の取得
https://www.uniprot.org/uniprot/Q04944.fasta
にアクセスすると、アミノ酸配列をFASTA形式で得ることができる。
ちなみにURL
https://rest.uniprot.org/uniprotkb/Q04944.fasta

```bash
$ for i in $(c ../pathway.tsv l cut -f1 l sort l uniq); do curl -SsfLOR https://rest.uniprot.org/uniprotkb/${i}.fasta; done 2> ../fasta.err &
```
([UniProt Help](https://www.uniprot.org/help/api_retrieve_entries))
