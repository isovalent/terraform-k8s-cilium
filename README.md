# terraform-k8s-cilium

An opinionated Terraform module that can be used to install and manage Cilium on top of a Kubernetes cluster.

> [!IMPORTANT]
> This Terraform module is not part of [Isovalent Networking for Kubernetes](https://isovalent.com/product/).
> For supported install methods of Isovalent's enterprise products, please see the [Isovalent Enterpise Platform documentation](https://docs.isovalent.com/).

## Prerequisites
Ensure the Helm repository is pre-configured (the one you're referring to in the `cilium_helm_chart` input variable). Example:
```bash
helm repo add cilium https://helm.cilium.io/
```

Check the official Cilium [Installation using Helm](https://docs.cilium.io/en/stable/installation/k8s-install-helm/#install-cilium) documentation for more details.

## License

Copyright 2022 Isovalent, Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
