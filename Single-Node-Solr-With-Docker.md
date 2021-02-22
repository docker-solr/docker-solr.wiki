# Before getting started

This guide assumes some basic knowledge of docker.
See https://docs.docker.com/get-started/ which may help get started running containers.

# Run solr

First up, run solr

```bash
docker run --name solr_demo  -p 8983:8983 solr:8 solr start -c -f
```

The above command will create a container called `solr_demo` that runs Solr in SolrCloud mode with a single Solr node and an embedded zookeeper.
You can access it via http://localhost:8983/solr/

Subsequent commands will assume you called your container `solr_demo` but you can adjust the commands if you name it something else.

# Enable security settings

Modern versions of solr have a largely pointless security process that prevents us easily using it.
For discovery-engine-collections to be able to upload new collections, we need to add a security file.

```bash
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

# Create collections

Now we can create collections by specifying the `SOLR_HOST`

```bash
SOLR_HOST=http://localhost:8983 npm run createCollections
```

You may want to only create a subset of the collections by modifying collections.js or supplying your own collections.js file.