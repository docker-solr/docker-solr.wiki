# Running a single node SolrCloud instance with docker

First up, run solr

```
docker run --name solr_demo  -p 8983:8983 solr:8 solr start -c -f
```
That runs Solr in SolrCloud mode with a single Solr and an embedded zookeeper.
You can access it via http://localhost:8983/solr/