# SageMaker HyperPod: my notes
My notes from learning Amazon SageMaker HyperPod: why it exists, how it sits on Kubernetes and Slurm, what it adds, and when I would use it. Every page has hand-drawn diagrams and ends with the AWS docs, workshops and public AWS GitHub repos its facts come from.
**Read it as a website:** https://mortezakiadi.github.io/HyperPod/
**More of my work:** [About me](https://mortezakiadi.github.io/aboutme/)
## Pages
| Page | What it covers |
|---|---|
| [Why HyperPod exists](why/index.html) | The problems it solves, what HyperPod is, and what a cluster is made of. |
| [HyperPod and Kubernetes](kubernetes/index.html) | What EKS runs, what HyperPod runs, where the nodes live, and what HyperPod adds on top of EKS. |
| [Slurm or EKS?](slurm-vs-eks/index.html) | The two orchestrators side by side, Slurm on EKS with Slinky, and how I would choose. |
| [How HyperPod heals a run](resiliency/index.html) | Health checks, node labels, node replacement and job auto-resume. |
| [Capacity, recipes and checkpoints](training-features/index.html) | Training plans, Spot, flexible groups, recipes, tiered and checkpointless training, GPU partitions. |
| [Sharing, watching and serving](sharing-and-serving/index.html) | Task governance, usage reports, observability and model serving. |
| [Why people use it, and when not to](when-to-use/index.html) | HyperPod against plain EKS, SageMaker training jobs, ParallelCluster and PCS. |
| [Lab 1: a CPU cluster, a DDP job and a node replacement](lab-cpu-cluster/index.html) | My hands-on lab: a two-node CPU cluster, the AWS DDP sample, one node replaced and the job resumed, then torn down. |
## How it is built
Plain HTML with no build step. `assets/site.css` and `assets/road.js` are copies from my about-me site, so this site stands alone. To read it locally, run `python3 -m http.server` in this folder and open http://localhost:8000/.
