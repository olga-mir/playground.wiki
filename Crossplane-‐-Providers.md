# Introduction

Crossplane section of this Wiki space is aimed at Platform Engineers with limited to no prior Crossplane experience, but have good understanding of Kubernetes, GitOps and cloud. 

My goal is to provide deeper insights into Crossplane concepts, demonstrate deployment patterns beyond basic examples from official documentation. This page focuses on Providers. 

Note: This project uses Crossplane `v2.0-preview` version, with GA expected in Aug 2025.

# Providers

Providers documentation explains the concepts but does not describe implementation details or nuances. When it comes to deploying providers these details are very important to understand, in particular in this context the `package` concept and flows how provider gets installed. 

So first off, make sure you are familiar with [Providers](https://docs.crossplane.io/latest/concepts/providers/) and Packages. The closest source in user facing docs is [Configuration Packages](https://docs.crossplane.io/latest/concepts/packages/), but Configuration only confusing already confusing matters at this stage.

At this stage all that we know is that provider is installed from a package and a package is an OCI compliant artefact.

## Provider Installation - High Level

Apply provider manifest, will take a basic manifest from this repo [crossplane-contrib-provider-gcp-cloudrun](https://github.com/olga-mir/playground/blob/90284642c5c10e806a42173fd86271e47612a2fc/platform/crossplane/providers/gcp-provider-cloudrun.yaml#L4) :

```
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: crossplane-contrib-provider-gcp-cloudrun
spec:
  package: xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun:v1.14.0
```

This is a custom resource watched by the core crossplane pod (`pkg.crossplane.io`). Crossplane reads this manifest and pulls specified package. This is a small detail but it is important one, for example it will require crossplane to be able to pull from OCI registry, which is not a typical permission for k8s workloads.

And this is all that `crossplane` pod needs in order to get provider running (assuming all the permissions, resources and networking is configured in the environment).

```
 % k get providers crossplane-contrib-provider-gcp-cloudrun
NAME                                       INSTALLED   HEALTHY   PACKAGE                                                               AGE
crossplane-contrib-provider-gcp-cloudrun   True        True      xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun:v1.14.0   32m
```

And we have the pod running too

```
% k get po
NAME                                                              READY   STATUS    RESTARTS      AGE
crossplane-949867c5b-lnnmt                                        1/1     Running   0             29m
crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4-7b59nzpkv   1/1     Running   0             28m
```

We also have CRDs and more resources but will get there in a moment.

Why Crossplane needs to read this "package"? What image does the provider pod run? and where does the information about this image come from?

## Package, Image, OCI Artifact

The provider pod runs exactly the same "thing" as what we supplied as a "package" in Provider custom resource.

```
% k get po crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4-7b59nzpkv -o "custom-columns=CONTAINER:.spec.containers[0].name,IMAGE:.spec.containers[0].image" 
CONTAINER         IMAGE
package-runtime   xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun:v1.14.0
```

Crossplane package (xpkg) and docker images are both types of OCI artefacts. OCI artefact is nothing more than a collection of "layers" with metadata and structure. You can push a a movie video file into a layer, package it as a docker image and push to docker registry. And people were doing all sorts of weird things - if anything can be used as a database (or as a storage for this matter), it will be. (including kubernetes itself that was used as database by some enterprising folks, but I digress).


### Provider package OCI mediaType

So let's look what's inside this packages. Pull this locally and inspect:

```bash
% docker manifest inspect xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun:v1.14.0
```
will produce:
```json
{
   "schemaVersion": 2,
   "mediaType": "application/vnd.docker.distribution.manifest.list.v2+json",
   "manifests": [
      {
         "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
         "size": 1171,
         "digest": "sha256:6ed08df713f395bf0ce37f165dfa6cb3f3114d0db7e172a0b0c1fcc4e55899c7",
         "platform": {
            "architecture": "amd64",
            "os": "linux"
         }
      },
      {
         "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
         "digest": "... similar content for arm....",
      }
   ]
}
```

This is a multi-platform build so we'll need to work a bit harder.

```
% docker manifest inspect xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun@sha256:6ed08df713f395bf0ce37f165dfa6cb3f3114d0db7e172a0b0c1fcc4e55899c7 | jq '{mediaType, config: {mediaType: .config.mediaType}, layers: [.layers[] | {mediaType, annotations}]}'
```
produces:
```
{
  "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
  "config": {
    "mediaType": "application/vnd.docker.container.image.v1+json"
  },
  "layers": [
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "annotations": {
        "io.crossplane.xpkg": "base"
      }
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "annotations": {
        "io.crossplane.xpkg": "upbound"
      }
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
    }
  ]
}
```

aha, so now we see it is a **docker image** (`vnd.docker.image`), and it is a **crossplane package** as seen from the annotations. 

* layer1 - base image
* layer2 - crossplane base package
* layer3 - something upbound
* layer4 - largest layer (61MB) which is likely the "meat of it"

tip: you can also use `docker image inspect <imageid>` but it doesn't have image types.


### Inside docker container

But we are really curious, aren't we? Let's run the image and see what's inside:

```
% docker run -it --entrypoint /bin/sh af70f72afc56
~ $ ls
bin           dev           etc           home          lib           media         mnt           opt           package.yaml  proc          root          run           sbin          srv           sys           tmp           usr           var
~ $ head -3 package.yaml
---
apiVersion: meta.pkg.crossplane.io/v1
kind: Provider
```

This is the package.yaml that is supplied by the package authors. `meta.pkg.crossplane.io` is not a type available in the cluster and is not a deployable manifests. This is common pattern to designate a type that is intended to be used solely on client side. apiVersion and kind are useful to define schema spec and enjoy the same tools for schema.

In this case it is a 20K line file, what's in there?
```
$ grep -E "^kind: CustomResourceDefinition|^  name:" package.yaml
  name: provider-gcp-cloudrun
kind: CustomResourceDefinition
  name: domainmappings.cloudrun.gcp.upbound.io
kind: CustomResourceDefinition
  name: serviceiammembers.cloudrun.gcp.upbound.io
kind: CustomResourceDefinition
  name: services.cloudrun.gcp.upbound.io
kind: CustomResourceDefinition
  name: v2jobs.cloudrun.gcp.upbound.io
kind: CustomResourceDefinition
  name: v2services.cloudrun.gcp.upbound.io
```

All the CRDs that this provider implements.

### As a docker image that provider pod runs

On the provider deployment there is no `args` or `cmd`, in the default installation. The information what to execute when image is launched is available in the image itself. In `docker image inspect` you can find `entrypoint` (and other config such as path, env, and many more). This is by the way explains why you need `--entrypoint` param when running docker image locally `docker run -it --entrypoint /bin/sh af70f72afc56`, try without it and see what happens. 

And inside the same container from previous section, you can see how k8s knows to run this "crossplane package" which is also a "docker image":

```
~ $ which provider
/usr/local/bin/provider
~ $ /usr/local/bin/provider --help
usage: provider [<flags>]

Terraform based Crossplane provider for GCP

Flags:
      --help                     Show context-sensitive help (also try --help-long and --help-man).
  -d, --debug                    Run with debug logging.
  -s, --sync=1h                  Sync interval controls how often all resources will be double checked for drift.
      --poll=10m                 Poll interval controls how often an individual resource should be checked for drift.
      --poll-state-metric=5s     State metric recording interval
  -l, --leader-election          Use leader election for the controller manager.
      --max-reconcile-rate=100   The global maximum rate per second at which resources may checked for drift from the desired state.
      --namespace="crossplane-system"
                                 Namespace used to set as default scope in default secret store config.
...
```


## Provider Resources and RBAC

That was a deep-dive to the depth of the package/image. Let's get to the surface and explore what happens on k8s level. The knowledge covered in the above sections will come in handy.

When provider is installed we get all CRDs that this provider implements. 

Each provider will also define its own `providerConfig` and `providerConfigUsages`. There is no way to get all `providerConfigs` with basic kubectl across all providers. e.g.

```
providerconfigs                                         gcp.upbound.io/v1beta1                        false        ProviderConfig
providerconfigusages                                    gcp.upbound.io/v1beta1                        false        ProviderConfigUsage
providerconfigs                                         github.upbound.io/v1beta1                     false        ProviderConfig
providerconfigusages                                    github.upbound.io/v1beta1                     false        ProviderConfigUsage
providerconfigs                                         kubernetes.crossplane.io/v1alpha1             false        ProviderConfig
providerconfigusages                                    kubernetes.crossplane.io/v1alpha1             false        ProviderConfigUsage
```

And back to our Cloud Run provider, these are the resources that we can now use either directly or in compositions:
```
% k api-resources | grep cloudrun 
domainmappings                                          cloudrun.gcp.upbound.io/v1beta2               false        DomainMapping
serviceiammembers                                       cloudrun.gcp.upbound.io/v1beta2               false        ServiceIAMMember
services                                                cloudrun.gcp.upbound.io/v1beta2               false        Service
v2jobs                                                  cloudrun.gcp.upbound.io/v1beta2               false        V2Job
v2services                                              cloudrun.gcp.upbound.io/v1beta2               false        V2Service
```

These are all new types. `crossplane-rbac-manager` can automate roles for these new types as described here: https://docs.crossplane.io/latest/concepts/pods/#rbac-manager-pod

When crossplane installs a provider it also creates a resource `providerrevision` for that provider revision, as the name suggests.

```
% k get providerrevision crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4 -o yaml | yq .status.objectRefs                                                                                                                                                          develop 20:43:53
- apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  name: v2services.cloudrun.gcp.upbound.io
  uid: b744cc1b-9185-4b1b-baa3-f15ae24cf783
- apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  name: v2jobs.cloudrun.gcp.upbound.io
  uid: c2421cd8-8fba-4e4e-afac-fd220c54f699
....
```

And we already saw how crossplane pod has this information before the provider pod is even started.

### Crossplane roles

When the provider is being born, new RBAC resources are created for it automatically (if not disabled).

```
% k get clusterrole | grep crossplane 
...
crossplane-admin                                                                                2025-07-23T08:07:18Z
crossplane-browse                                                                               2025-07-23T08:07:18Z
crossplane-edit                                                                                 2025-07-23T08:07:18Z
crossplane-rbac-manager                                                                         2025-07-23T08:07:18Z
crossplane-view                                                                                 2025-07-23T08:07:18Z
crossplane:aggregate-to-admin                                                                   2025-07-23T08:07:18Z
crossplane:aggregate-to-browse                                                                  2025-07-23T08:07:18Z
crossplane:aggregate-to-edit                                                                    2025-07-23T08:07:18Z
crossplane:aggregate-to-view                                                                    2025-07-23T08:07:18Z
...
```

These are base roles, and Crossplane then uses k8s aggregated roles feature. When a new provider revision is created a set of new clusterroles  is defined: 

```
crossplane:provider:crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4:aggregate-to-edit     2025-07-23T08:08:27Z
crossplane:provider:crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4:aggregate-to-view     2025-07-23T08:08:27Z
crossplane:provider:crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4:system                2025-07-23T08:08:27Z
```

and corresponding bindings are created too. Provider pod of this revision will be using `crossplane:provider:crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4:system` role bound to the SA which also carries revision information in its name.

Logs to illustrate the above. 

**ClusterRoles and Bindings created by RBAC manager:**

<img width="950" alt="Screenshot 2025-07-23 at 9 08 05 pm" src="https://github.com/user-attachments/assets/894995ea-15d4-4e68-beab-4ed071b11fc3" />
<a href="https://github.com/olga-mir/playground/blob/develop/docs/images/crossplane-rbac.png?raw=true" target="_blank">
  <img src="https://github.com/olga-mir/playground/blob/develop/docs/images/crossplane-rbac.png?raw=true" />
</a>

**CRDs created by Crossplane itself:**

This also shows role aggregation in action.

<a href="https://github.com/olga-mir/playground/blob/develop/docs/images/crossplane-rbac-and-crd.png?raw=true" target="_blank">
  <img src="https://github.com/olga-mir/playground/blob/develop/docs/images/crossplane-rbac-and-crd.png?raw=true" />
</a>

## Upjet Framework

### State management

## provider-template


# Other resources

https://github.com/crossplane/crossplane/blob/b98b81cd96886df1038508800dc574f0ad5e821f/design/one-pager-package-format-v2.md 

https://github.com/crossplane/crossplane/blob/main/contributing/guide-provider-development.md - building a provider. However using something like template-provider should provide this OOTB.
