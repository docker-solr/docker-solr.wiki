# Run solr

First up, run solr

```
docker run --name solr_demo  -p 8983:8983 solr:8 solr start -c -f
```
That runs Solr in SolrCloud mode with a single Solr and an embedded zookeeper.
You can access it via http://localhost:8983/solr/

# Enable security settings

Modern versions of solr have a largely pointless security process that prevents us easily using it.
For discovery-engine-collections to be able to upload new collections, we need to add a security file.

```
docker exec solr_demo /opt/solr/server/scripts/cloud-scripts/zkcli.sh -zkhost localhost:9983 -cmd put /security.json <<EOF
{
  "authentication": {
    "blockUnknown": false,
    "class": "solr.BasicAuthPlugin",
    "credentials": {
      "solr": "Cn7/fobeJuqccFVdT59XTCxqvD0RVN1oHMcv1nMrJ/U= BswPrWztvzAyNMlkB2kTkcAqR2u9mcuL3JMHf9BmX1U="
    },
    "forwardCredentials": false,
    "realm": "Solr"
  },
  "authorization": {
    "class": "solr.RuleBasedAuthorizationPlugin",
    "permissions": [],
    "user-role": {}
  }
}
EOF
```

The above command, if copied precisely, will create a solr user with the password "solr", which will allow discovery-engine-collections the ability to upload configsets.