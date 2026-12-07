# SageMaker HyperPod

A plain-words summary of the [AWS SageMaker HyperPod documentation](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod.html) and three AWS workshops: [Advanced model customization on Amazon SageMaker AI](https://catalog.workshops.aws/workshops/4cadb467-53c4-4fec-8d59-eb837dc02dc3/en-US), [SageMaker HyperPod EKS for AWS Hosted Events](https://catalog.workshops.aws/workshops/5344c881-4077-471e-aedf-2944bd6fe8eb/en-US) and [SageMaker HyperPod EKS](https://catalog.us-east-1.prod.workshops.aws/workshops/2433d39e-ccfe-4c00-9d3d-9917b729258e/en-US). One page per topic. Each branch is a tree you open line by line, and it lists the docs and workshop pages it came from.

**Read it as a website:** https://mortezakiadi.github.io/HyperPod/

**More of my work:** [About me](https://mortezakiadi.github.io/aboutme/)

## Topics

| Topic | Docs pages | Workshop pages | What it covers |
|---|---|---|---|
| [Getting started and operations](getting-started/index.html) | 17 | 11 | Quickstart, prerequisites, IAM and encryption, then topology, cluster events, operations and AMIs. |
| [Slurm clusters](slurm/index.html) | 62 | 0 | Creating and running Slurm clusters: lifecycle scripts, extensions, users, multiple head nodes, jobs, observability and resiliency. |
| [EKS clusters](eks-clusters/index.html) | 36 | 21 | Creating and managing EKS-orchestrated clusters: setup, the console and CLI, custom AMIs, storage, labels, capacity and autoscaling. |
| [Training on EKS](eks-training/index.html) | 34 | 29 | Running training jobs on EKS clusters: the HyperPod CLI and kubectl, the training operator, elastic and checkpointless training, tiered checkpoints and GPU partitions. |
| [Resiliency and observability on EKS](eks-resiliency-observability/index.html) | 26 | 26 | How EKS clusters find and fix bad nodes, and how to watch clusters, tasks and models. |
| [Task governance and usage reports](task-governance/index.html) | 21 | 14 | Sharing a cluster between teams: compute quotas, priorities, borrowing and preemption, and reports of who used what. |
| [Deploying models](inference/index.html) | 35 | 18 | Serving models on HyperPod: the inference operator, deploying from JumpStart, S3, FSx and Hugging Face, scaling, gateways, performance and troubleshooting. |
| [Recipes and model customization](recipes/index.html) | 20 | 38 | Training recipes and their settings, the recipe tutorials, and the workshop labs for continued pre-training, supervised fine-tuning and DPO. |
| [Ray on HyperPod](ray/index.html) | 41 | 4 | Running Ray on EKS clusters with KubeRay: workloads, notebooks, the dashboard, resilient training, governance, Ray Serve and metrics. |
| [Studio, IDEs and notebooks](studio/index.html) | 30 | 2 | Using HyperPod from SageMaker Studio, and running interactive spaces with IDEs and notebooks on EKS clusters. |

## How it is built

Plain HTML with no build step. `assets/site.css` and `assets/road.js` are copies from my about-me site, so this site stands alone. To read it locally, run `python3 -m http.server` in this folder and open http://localhost:8000/.
