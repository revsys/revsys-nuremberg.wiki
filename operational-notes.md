
# deployment tags

A [fluxcd](https://github.com/fluxcd/flux2) [receiver](https://fluxcd.io/flux/guides/webhook-receivers/#define-a-git-repository-receiver) is configured for each deployable environment to receive webhooks on [**create**](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#create) events.  Each receiver monitors its own variation of the git tag, `[environment]/deploy`.

A similar tag, `last/[environment]/deploy` is maintained as a human-friendly reference in the case of needing to rollback a deployment quickly.

# justfile targets

The scripted components for building and deploying a container-image are contained in the project root's [justfile](https://github.com/revsys/revsys-nuremberg/blob/main/justfile).  The primary target is CI; however, running these commands locally works assuming access to the upstream registry.

## primary targets


| target | args | summary |
|--------|------|---------|
| build | | |
| test | | |
| push | | | 
| deploy | | | 
| regen-solr-image | | | 

## utility targets

| target | args | summary |
|--------|------|---------|
| regen-requirements | | |
| bump | | |
| solr-dc | | | 
| ci-dc | | | 

## informational targets


* build step='release' action='--load' verbosity='1' # build [step], tag it with {{IMAGE_REGISTRY}}:{{VERSION}}-{{step}} except for release target
    layers                     # display image layer names (e.g.: just build [name])
    list
    registry
    shell                      # Get a bash shell in the web container
    tag
    update-local-tags
    version


```mermaid
%%{init: { "theme": "neutral" } }%%


graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```