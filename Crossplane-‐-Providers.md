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

## Package, Image, OCI Artefact

The provider pod runs exactly the same "thing" as what we supplied as a "package" in Provider custom resource.

```
% k get po crossplane-contrib-provider-gcp-cloudrun-e81f3141feb4-7b59nzpkv -o "custom-columns=CONTAINER:.spec.containers[0].name,IMAGE:.spec.containers[0].image" 
CONTAINER         IMAGE
package-runtime   xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun:v1.14.0
```

Crossplane package (xpkg) and docker images are both types of OCI artefacts. OCI artefact is nothing more than a collection of "layers" with a bit of metadata. You can copy a video into a layer and package it as a docker image. And people were doing all sorts of weird things - if anything can be used as a database (or as a storage for this matter), it will be.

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
         "size": 1171,
         "digest": "sha256:4c4f48db16ec2e48034fdeaa1d39a413fa176db59c1cac529acfbe3ed4fad6ce",
         "platform": {
            "architecture": "arm64",
            "os": "linux"
         }
      }
   ]
}
```

ok, this is a multi platform build so we need to work a little bit harder.

```
% docker manifest inspect xpkg.crossplane.io/crossplane-contrib/provider-gcp-cloudrun@sha256:6ed08df713f395bf0ce37f165dfa6cb3f3114d0db7e172a0b0c1fcc4e55899c7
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
      "annotations": null
    },
    {
      "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
      "annotations": null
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
      "annotations": null
    }
  ]
}
```
aha, so now we see it is a docker image, and it is a crossplane package as seen from the annotations. 

From full output below you can see more details about layers
layer1 - base image
layer2 - crossplane base package
layer3 - something upbound
layer4 - largest layer (61MB) which is likely the "meat of it"
<details>
  <summary>full output</summary>
```json
{
        "schemaVersion": 2,
        "mediaType": "application/vnd.docker.distribution.manifest.v2+json",
        "config": {
                "mediaType": "application/vnd.docker.container.image.v1+json",
                "size": 2525,
                "digest": "sha256:b84db83850ad101a88e990c5dfad519f633a67196a8a87a71368fcd5dc4555a1"
        },
        "layers": [
                {
                        "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
                        "size": 4157355,
                        "digest": "sha256:5872c7cbf9b363730240e0bf81e4bfa2ef2ece0c31bd7ec9e99770d8e56abc2e"
                },
                {
                        "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
                        "size": 1162796,
                        "digest": "sha256:85ebb781fe4163ea929c4d6ee1e323c2467c1b1411a282c1acd22a11f28e080c"
                },
                {
                        "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
                        "size": 196412,
                        "digest": "sha256:70d892b90bb25aa0330aec62975d1cda3dd2bd47a3513371906084e8ffa6a74b",
                        "annotations": {
                                "io.crossplane.xpkg": "base"
                        }
                },
                {
                        "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
                        "size": 942,
                        "digest": "sha256:dd844e9dc563c2261f04310eb2370c15e9629a85057283e8e25461b83bffd455",
                        "annotations": {
                                "io.crossplane.xpkg": "upbound"
                        }
                },
                {
                        "mediaType": "application/vnd.docker.image.rootfs.diff.tar.gzip",
                        "size": 61541180,
                        "digest": "sha256:755356480b9d7950ab796f9690ed4f338493f9258125d17940812b348d55069d"
                }
        ]
}
```
</details>


# Other resources

https://github.com/crossplane/crossplane/blob/b98b81cd96886df1038508800dc574f0ad5e821f/design/one-pager-package-format-v2.md 

## Packaging and installation


## Upjet Framework

### State management

## provider-template



