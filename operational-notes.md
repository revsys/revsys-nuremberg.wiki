
```mermaid

stateDiagram-v2

    solrCheck: check for new sqlite data set
    state solrCheck {
      [*] --> changeDetected

      changeDetected: does last commit to *latest.sql* == HEAD?
      state changeDetected <<choice>>
     
      changeDetected --> checkCurrentSolrExists: False
      changeDetected --> regenSolr: True

      state checkCurrentSolrExists <<choice>>
      checkCurrentSolrExists: does solr image exist?
      checkCurrentSolrExists --> pullSolrImage: True
      checkCurrentSolrExists --> regenSolr: False
     
      note left of checkCurrentSolrExists
        docker manifest inspect $( just tag )-solr
      end note 
      
      regenSolr: just regen-solr-image
      regenSolr --> untagSolrImage

      pullSolrImage: docker pull $( just tag )-solr
      pullSolrImage --> untagSolrImage

      untagSolrImage: docker tag $( just tag )-solr solr
      untagSolrImage --> postCheck
      note left of untagSolrImage
        untag image
      end note
      
    }

   postCheck: build and test
   state postCheck {
     [*] --> bumpVersion
     bumpVersion --> retagSolrImage
     retagSolrImage: docker tag solr $( just tag )-solr
     retagSolrImage --> buildTestRunner
     buildTestRunner: just build tester
     buildTestRunner --> runTests
     runTests: just test
     runTests --> [*]
  

 bumpVersion: update build version metadata
    note left of bumpVersion
      only fires on main
    end note
    state bumpVersion {
      [*] --> bvPatch: on PR merge
      [*] --> bvMerge: on direct push
      bvPatch: just bump patch
      bvPatch --> [*]
      bvMerge: just bump build
      bvMerge --> [*]
    }
 }
```



# deployment tags

A [fluxcd](https://github.com/fluxcd/flux2) [receiver](https://fluxcd.io/flux/guides/webhook-receivers/#define-a-git-repository-receiver) is configured for each deployable environment to receive webhooks on [**create**](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#create) events.  Each receiver monitors its own variation of the git tag, `[environment]/deploy`.

A similar tag, `last/[environment]/deploy` is maintained as a human-friendly reference in the case of needing to rollback a deployment quickly.

# justfile targets

The scripted components for building and deploying a container-image are contained in the project root's [justfile](https://github.com/revsys/revsys-nuremberg/blob/main/justfile).  The primary target is CI; however, running these commands locally works assuming access to the upstream registry.

---

## primary

* build
* push
* test
* regen-solr-image

<details>
<summary> ... </summary>

<p>

| target | args | summary |
|--------|-----:|---------|
| build | step <br> action <br> verbosity |  corresponds to image layer id <br> (`--load` or `--push`) <br> `''` for _quiet_ |
| push |  step | ibid. | 
| test | _none_ | test-run as seen in CI ||
| deploy | env | execute deployment to `env` environment | 
| regen-solr-image | _none_ | sequence for generating the [django-haystack](https://github.com/django-haystack/django-haystack) [solr](https://https://solr.apache.org/) index and loading it to a container image | 


</p>

</details>

---

## utility

* regen-requirements
* bump
* solr-dc
* ci-dc

<details>
<summary> ... </summary>
<p>

| target | args |  summary |
|--------|------|----------|
| regen-requirements | _none_ | use pip-compile to regenerate [web/requirements.txt](https://github.com/revsys/revsys-nuremberg/blob/main/web/requirements.txt) and [web/requirements.prod.txt](https://github.com/revsys/revsys-nuremberg/blob/main/web/requirements.prod.txt) | 
| bump | part <br> args | one of: _major, minor, patch, build_ <br> additional bump2version CLI flags (e.g.: `--dry-run --verbose`) | 
| solr-dc | _none_ | wrapper for regen-solr-image docker-compose environment | 
| ci-dc  | _none_ | wrapper for CI docker-compose environment |

</p>
</details>

---

## convenience

* layers
* registry
* tag
* version

<details>
<summary> ... </summary>
<p>

| target | summary |
|--------|---------|
| layers | list layer ids from `./Dockerfile` | 
| registry | display registry string | 
| tag | registry + image version | 
| version | image version | 

</p>
</details>

---

