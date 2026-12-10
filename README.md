# FilOz GitHub Actions runners

FilOz operates [RunsOn](https://runs-on.com/) Flex in AWS `us-west-2` (Oregon) for participating repositories in [`filecoin-project`](https://github.com/filecoin-project) and [`FilOzone`](https://github.com/FilOzone). This guide covers how to choose a runner, update a workflow, and verify the result.

FilOz runs one RunsOn stack per GitHub org, both in the default RunsOn `production` environment. Each stack has its own private GitHub App ([filecoin-project](https://github.com/organizations/filecoin-project/settings/installations/185804521), [FilOzone](https://github.com/organizations/FilOzone/settings/installations/185777366)), which receives queued GitHub Actions jobs from the repositories it is installed on. The stack's RunsOn service on ECS Fargate processes those jobs and starts temporary EC2 runners. Each runner executes one job and its instance is terminated afterward. [RunsOn Flex architecture](https://runs-on.com/docs/flex-vs-fleet/#flex-architecture)

## Runner specifications

These configurations have been used in Filecoin CI. Start with the smallest profile that fits the workload, then check runtime and resource usage on a PR. Each profile below uses a 64 GiB gp3 root disk (`volume=64gb:gp3`).

| Use case | Architecture | vCPU | RAM | `family` | `image` |
| --- | --- | ---: | ---: | --- | --- |
| Small tests | x64 | 4 | 8 GiB | `c6a+c7a` | `ubuntu24-full-x64` |
| Larger builds and tests | x64 | 8 | 16 GiB | `c6a+c7a` | `ubuntu24-full-x64` |
| Parallel integration tests | x64 | 16 | 32 GiB | `c6a+c7a` | `ubuntu24-full-x64` |
| Memory-intensive tests such as [Lotus NI-PoRep](https://github.com/filecoin-project/lotus/blob/master/itests/niporep_manual_test.go) | x64 | 16 | 64 GiB | `m6a+m7a` | `ubuntu24-full-x64` |
| Small ARM64 tests | ARM64 | 4 | 8 GiB | `c7g+c8g` | `ubuntu24-full-arm64` |
| Larger ARM64 builds and tests | ARM64 | 8 | 16 GiB | `c7g+c8g` | `ubuntu24-full-arm64` |

Instance families: [C6a](https://aws.amazon.com/ec2/instance-types/c6a/) · [C7a](https://aws.amazon.com/ec2/instance-types/c7a/) · [M6a](https://aws.amazon.com/ec2/instance-types/m6a/) · [M7a](https://aws.amazon.com/ec2/instance-types/m7a/) · [C7g](https://aws.amazon.com/ec2/instance-types/c7g/) · [C8g](https://aws.amazon.com/ec2/instance-types/c8g/). Images: [Runner images](#runner-images). Examples: [builtin-actors](https://github.com/filecoin-project/builtin-actors/pull/1836) · [Lotus profiles](https://github.com/filecoin-project/lotus/pull/14081)

### Read an EC2 instance type

This guide uses [AWS's terms](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html): an instance type such as `c7a.2xlarge` is an instance family (`c7a`: series `c`, generation `7`, options `a`) plus an instance size (`2xlarge`).

Match the instance architecture to the image and any native binaries the job uses. For example, select `ubuntu24-full-arm64` with `c7g` or `c8g`.

### C5 instance sizes

C5 uses Intel Xeon x64 processors. These sizes are useful when comparing Intel and AMD runners with the same CPU and memory allocation.

| EC2 instance | vCPU | RAM |
| --- | ---: | ---: |
| `c5.large` | 2 | 4 GiB |
| `c5.xlarge` | 4 | 8 GiB |
| `c5.2xlarge` | 8 | 16 GiB |
| `c5.4xlarge` | 16 | 32 GiB |

For a comparison run on a specific C5 instance, use its full type in the RunsOn label, for example `family=c5.xlarge`. [AWS C5 specifications](https://aws.amazon.com/ec2/instance-types/c5/)

### GPU instances

These x64 instance types each have one NVIDIA GPU. The GPU memory column uses the values reported in AWS's EC2 instance specifications. CUDA compute capability describes the GPU's hardware target.

| EC2 instance | GPU | vCPU | System RAM | GPU memory | CUDA compute capability |
| --- | --- | ---: | ---: | ---: | --- |
| `g4dn.xlarge` | NVIDIA T4 | 4 | 16 GiB | 16 GiB | 7.5 (`sm_75`) |
| `g5.xlarge` | NVIDIA A10G | 4 | 16 GiB | 22 GiB | 8.6 (`sm_86`) |
| `g6.xlarge` | NVIDIA L4 | 4 | 16 GiB | 22 GiB | 8.9 (`sm_89`) |
| `g6e.xlarge` | NVIDIA L40S | 4 | 32 GiB | 44 GiB | 8.9 (`sm_89`) |

[AWS accelerated instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/ac.html) · [NVIDIA CUDA compute capabilities](https://developer.nvidia.com/cuda/gpus)

Select a GPU instance and a compatible image for tests that execute kernels on the GPU. The Rust proofs GPU test uses `ubuntu24-gpu-x64`, a 64 GiB gp3 root disk, and `family=g6e.xlarge+g6.xlarge+g5.xlarge+g4dn.xlarge`. It uses the RunsOn default of trying Spot first and falling back to On-Demand if Spot capacity is unavailable. Match the test's CUDA targets and memory needs before reusing the same candidate list. [Rust proofs GPU workflow](https://github.com/filecoin-project/rust-fil-proofs/blob/master/.github/workflows/ci.yml#L138)

## Runner images

`family` selects the hardware. `image` selects the OS and preinstalled software. The following Ubuntu 24.04 images are published by RunsOn.

| Image | Architecture | Preinstalled components | Use it for |
| --- | --- | --- | --- |
| `ubuntu24-full-x64`, `ubuntu24-full-arm64` | x64, ARM64 respectively | GitHub Actions runner, Docker, Git, Python, Node.js, Java, Rust, GCC, Clang, CMake, and common tools | Builds and tests that use the preinstalled toolchains |
| `ubuntu24-minimal-x64`, `ubuntu24-minimal-arm64` | x64, ARM64 respectively | GitHub Actions runner, Docker with Buildx and Compose, Git, and Python 3 | Container-based jobs and jobs that install their toolchains in the workflow |
| `ubuntu24-gpu-x64` | x64 | Full x64 image software plus the NVIDIA driver, CUDA Toolkit, and NVIDIA Container Toolkit | Tests that use NVIDIA GPUs, including CUDA workloads in Docker |

[RunsOn Linux images](https://runs-on.com/docs/runners/platforms/linux/) · [RunsOn GPU images](https://runs-on.com/docs/runners/platforms/gpu/) · [Image build configuration](https://github.com/runs-on/runner-images-for-aws/blob/main/config.yml)

RunsOn rebuilds its Linux images on a 15-day schedule. Exact package versions can change between builds and the package lists can differ by architecture. Check required versions in a test run with commands such as `docker --version` or `gcc --version`. On GPU runners, use `nvidia-smi` for the GPU model and driver and `nvcc --version` for the CUDA compiler version. Keep version-specific setup in the workflow when the job depends on it.

For repository-specific dependencies, a job can request an approved custom AMI with `ami=`. Curio uses a custom AMI with YugabyteDB, PostgreSQL 18 and the Harmony test schema, Lotus, and proof parameters. Curio's `.github/runs-on.yml` records the AMI used by its test workflow. [Curio CI image build guide](https://github.com/filecoin-project/curio/blob/main/scripts/ci-scripts/README.md)

## Use a runner in a workflow

A repository can use RunsOn once an org owner adds it to the org's RunsOn app: [filecoin-project](https://github.com/organizations/filecoin-project/settings/installations/185804521) · [FilOzone](https://github.com/organizations/FilOzone/settings/installations/185777366). Then set `runs-on:` on the job that should use the EC2 runner. For example, this matrix requests a 4 vCPU x64 instance with 8 GiB of RAM and a 64 GiB root disk per job.

```yaml
jobs:
  test:
    strategy:
      matrix:
        suite: [unit, integration]
    runs-on: runs-on=${{ github.run_id }}-${{ github.run_attempt }}-test-${{ strategy.job-index }}/env=production/cpu=4/ram=8/family=c6a+c7a/image=ubuntu24-full-x64/volume=64gb:gp3
    steps:
      - run: echo "Running ${{ matrix.suite }} tests"
```

Use a distinct job identifier such as `test` in each job definition. In a matrix, `strategy.job-index` distinguishes the jobs within that definition.

| Label | What it controls |
| --- | --- |
| `runs-on=…` | The unique label used to match the runner to the job. |
| `env=production` | The RunsOn environment (stack, GitHub App, IAM role, and network) that handles the job. |
| `cpu=4` | Requested vCPU count. |
| `ram=8` | Requested memory in GiB. |
| `family=c6a+c7a` | Eligible EC2 instance families. A series-and-generation prefix such as `c7` matches every family that starts with it, including ARM64 families such as `c7g`. Use a full instance type such as `c7a.xlarge` to request a specific type. |
| `image=ubuntu24-full-x64` | Runner image and architecture. |
| `ami=ami-…` | An approved AMI ID to boot directly. |
| `volume=64gb:gp3` | Size and type of the root EBS volume. |
| `spot=false` | Requests On-Demand instead of Spot capacity. The default, `spot=true`, tries Spot first and falls back to On-Demand when Spot has no capacity. |

RunsOn launches an instance type from the listed families with exactly the requested `cpu` and `ram`. Ranges such as `cpu=4+8/ram=8+16` allow larger sizes too; widen both, because each limit applies on its own. Requesting families and sizes this way, instead of one instance type, gives Spot more capacity pools to draw from. Family names joined with `+` add more options, and their order does not set launch priority. For Spot, AWS chooses among the matches with its allocation strategy; for On-Demand, RunsOn chooses the lowest price. [RunsOn label reference](https://runs-on.com/docs/runners/labels/)

AWS can reclaim Spot capacity while a job runs. By default (`retry=when-interrupted`), RunsOn then starts GitHub's "Re-run failed jobs" for the workflow run, which reruns every failed job and the jobs that depend on them, for up to three workflow attempts in total. Any new capacity RunsOn launches for the rerun is On-Demand, but GitHub may assign the rerun to an existing Spot runner. [RunsOn `retry` label](https://runs-on.com/docs/runners/labels/#retry) Set `spot=false` for jobs that can't tolerate an interruption, such as releases, deployments, and long jobs that can't resume. [RunsOn Spot pricing](https://runs-on.com/docs/costs/spot-pricing/)

Some repositories generate the workflow's runner settings. For example, Lotus defines them in `cmd/ci/main.go` and passes them to the workflow through its test matrix. Update the profile there when tuning a Lotus job. [Lotus runner configuration](https://github.com/filecoin-project/lotus/pull/14081/files)

## Verify a configuration change

1. Run the affected workflow on a PR. In Actions, open the job and check **Set up job** for the runner details, including the EC2 instance type when available.
2. Check the RunsOn summary at the end of the job for CPU usage, peak memory, peak filesystem usage, and estimated cost when reported. Compare with a run of the same test suite and record the job links in the PR.
3. If the job stays queued, ask a repository maintainer to confirm that the RunsOn app is installed on the repository. If it is, share the run link with the FilOz CI maintainers so they can check launch errors, AWS quotas, and instance availability. [RunsOn troubleshooting](https://runs-on.com/docs/maintenance/troubleshooting/)

### Benchmark Intel and AMD runners

In early Lotus CI tests, the Intel instances tested took longer and cost more per completed job despite a lower hourly rate. Use the AMD profiles above as a starting point, and benchmark each build or test job you plan to move. The results can vary by repository, job, and instance type.

Run the same job several times on each candidate using the same commit, runner image, disk settings, and comparable cache conditions. Pin one exact instance type per candidate with `family=`. For example, `family=c7a.xlarge` and `family=c7i.xlarge` both give a small x64 job 4 vCPUs and 8 GiB of RAM. Use the same capacity type for both. Set `spot=false` for both if you want to measure runtime without Spot interruptions. Record job runtime and estimated cost per completed job. If the job normally uses Spot, also track queue time and retries in regular CI. [AWS compute-optimized instance specifications](https://docs.aws.amazon.com/ec2/latest/instancetypes/co.html)

## Security

These settings apply to both FilOz stacks. [RunsOn security model](https://runs-on.com/docs/control-plane/security/)

How jobs are kept apart:

- Each job runs on an EC2 instance that no other job has used, and the instance is terminated when the job ends. The runner registers with GitHub using a just-in-time configuration that is valid for one job.
- Runners accept no inbound traffic and allow only IMDSv2. Their IAM role cannot read Secrets Manager or touch the stack's EBS volumes and snapshots.
- Runners boot only from allowed AMIs: RunsOn's published images and FilOz's own images. An `ami=` label that names any other image fails to launch.

What repositories on the same stack share:

- All repositories on an org's stack share its runner IAM role and S3 cache bucket. RunsOn cache isolation scopes access for `actions/cache`, the `setup-*` actions, and Docker's `type=gha` backend to the job's repository. Jobs can restore caches from their own ref and the repository's default branch. Runs triggered by `pull_request` can also restore caches from the PR's base branch. Any entries those runs save are scoped to the PR's merge ref (`refs/pull/.../merge`). [RunsOn cache access rules](https://runs-on.com/docs/performance/caching/how-it-works/#scope-and-isolation) · [GitHub cache access rules](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#restrictions-for-accessing-a-cache)
- Tools such as `sccache` keep compiler caches in S3 because runners are discarded after each job. They write to S3 directly with the runner role, outside cache isolation, so their caches are shared across every repository on the stack and any job on the stack can read and overwrite them. [RunsOn: several repositories on one stack](https://runs-on.com/docs/control-plane/security/#several-repositories-on-one-stack)

What this means for workflows:

- Use `actions/cache` or the `setup-*` actions for caching. Don't use direct-S3 caches for anything a release or deployment consumes.
- In public repositories, an approved fork pull request runs in FilOz's AWS account with the stack's runner role and shared caches, so review its changes, including workflow files and build scripts, before approving the run. [Approving workflow runs from forks](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/approve-runs-from-forks)

## FAQ

### Why don't we run runners in more AWS regions?

EC2 instance quotas apply per region, so adding a region could increase capacity. A multi-region RunsOn Flex setup uses a separate environment, stack, and GitHub App in each region. Each job targets a stack by setting both `env` and `region` in its `runs-on` label. Every stack adds cost and infrastructure to maintain, so FilOz keeps both of its stacks in `us-west-2`. [RunsOn environments](https://runs-on.com/docs/control-plane/environments/#when-to-use-multiple-environments) · [EC2 instance quotas](https://docs.aws.amazon.com/ec2/latest/instancetypes/ec2-instance-quotas.html)

### Can a job run on either x64 or ARM64, whichever is available?

No. The `image` label sets the architecture, and a job uses one image. `family` can join several instance families with `+`, but they all need to match the image's architecture. A job that works on both architectures has to pick one per run. Choosing whichever architecture has capacity would need RunsOn's launcher to pick the image at launch time. FilOz has not requested this from RunsOn and will if queueing for one architecture becomes a problem.
