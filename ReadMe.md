# Building a Production-Grade Nextflow Container Image for HPC & Singularity

This guide provides step-by-step instructions for building, packaging, and deploying a standalone, production-grade **Nextflow** container image. This setup is specifically optimized for High-Performance Computing (HPC) environments running **Slurm** and **Apptainer / Singularity**.

---

## Key Features & Architecture

- **Base OS**: Ubuntu 22.04 LTS (Provides long-term glibc and toolchain stability).
- **Java Runtime**: OpenJDK 17 LTS Headless.
- **Nextflow Version**: Configurable via `NEXTFLOW_VERSION` build argument (defaults to `24.10.4` or `latest`).
- **Singularity Protection**: Pre-downloads Nextflow's Java framework JAR files during build time to prevent `Error: Unable to access jarfile` when executed under read-only HPC file systems.
- **POSIX Requirements**: Includes `procps` (`ps`, `top`), which Nextflow strictly requires for process resource monitoring.

---

## 1. The Production Dockerfile (`Dockerfile.nextflow`)

Create a file named `Dockerfile.nextflow` with the following content:

```dockerfile
# ==============================================================================
# Dedicated Dockerfile for Standalone Nextflow Engine
# Target Environment: HPC Slurm / Apptainer (Singularity)
# Base OS: Ubuntu 22.04 LTS
# ==============================================================================
FROM ubuntu:22.04

LABEL maintainer="Bioinformatics Core Infrastructure" \
      description="Dedicated standalone Nextflow execution engine for HPC" \
      version="24.10.4"

ENV DEBIAN_FRONTEND=noninteractive

# 1. Install system utilities, OpenJDK 17 LTS, and POSIX prerequisites
# Note: procps (containing the 'ps' command) is strictly required by Nextflow for process resource monitoring.
RUN apt-get update && apt-get install -y --no-install-recommends \
    openjdk-17-jre-headless \
    curl \
    wget \
    git \
    bash \
    procps \
    ca-certificates \
    graphviz \
    python3 \
    unzip \
    rsync \
    && rm -rf /var/lib/apt/lists/*

# 2. Configure Java and Nextflow environment variables
ENV JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
ENV NXF_HOME=/opt/nextflow_home
ENV PATH="${JAVA_HOME}/bin:/usr/local/bin:${PATH}"

# 3. Install target Nextflow version and pre-download the Java Framework/JAR dependencies
# Change NEXTFLOW_VERSION argument to 'latest' or a specific version tag as needed
ARG NEXTFLOW_VERSION=24.10.4
WORKDIR /opt/nextflow

RUN export NXF_VER=${NEXTFLOW_VERSION} && \
    curl -sRX GET "https://get.nextflow.io" | bash && \
    chmod +x nextflow && \
    mv nextflow /usr/local/bin/ && \
    mkdir -p /opt/nextflow_home && \
    chmod -R 777 /opt/nextflow_home && \
    nextflow -version

# 4. Set default working directory
WORKDIR /data

CMD ["/bin/bash"]
```

---

## 2. Building the Docker Image

Build the Docker image locally or on a machine with Docker root access.

### Standard Build (Default Version)

```bash
docker build -t nextflow-engine:24.10.4 -f Dockerfile.nextflow .
```

### Build with a Specific Version Override

You can override the `NEXTFLOW_VERSION` build argument to pull a specific release or `latest`:

```bash
docker build --build-arg NEXTFLOW_VERSION=latest -t nextflow-engine:latest -f Dockerfile.nextflow .
```

---

## 3. Converting to Singularity / Apptainer (`.sif`)

On HPC systems where Docker cannot be run directly due to security privileges, convert the Docker image into a Singularity Image File (`.sif`).

### Method A: Convert from Local Docker Daemon

```bash
singularity build nextflow-engine.sif docker-daemon://nextflow-engine:24.10.4
```

### Method B: Push to Registry & Pull on HPC

1. Push to Docker Hub or Quay.io:
   ```bash
   docker tag nextflow-engine:24.10.4 yourusername/nextflow-engine:24.10.4
   docker push yourusername/nextflow-engine:24.10.4
   ```
2. Pull directly on the HPC Login Node:
   ```bash
   singularity pull nextflow-engine.sif docker://yourusername/nextflow-engine:24.10.4
   ```

---

## 4. Verifying the Singularity Image

Test the `.sif` file on the HPC login or compute node to verify that Java and Nextflow execute without missing JAR errors:

```bash
singularity exec nextflow-engine.sif nextflow -version
```

**Expected Output:**
```text
      N E X T F L O W
      version 24.10.4 build 5932
      created 20-11-2024 16:32 UTC 
      cite doi:10.1038/nbt.3820
      http://nextflow.io
```

---

## 5. Submitting Slurm Jobs using `nextflow-engine.sif`

Below is an example Slurm batch submission script (`submit_nextflow.sh`) tailored for HPC clusters (such as the `cputest` partition with 20 cores and 40GB RAM allocation):

```bash
#!/bin/bash
#SBATCH --job-name=nextflow_hpc
#SBATCH --partition=cputest
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=20
#SBATCH --mem=40G
#SBATCH --time=24:00:00
#SBATCH --output=nextflow_%j.log
#SBATCH --error=nextflow_%j.err

# Load Apptainer / Singularity module
module load apptainer 2>/dev/null || module load singularity 2>/dev/null

# Obtain allocated CPU count
export NCPU=${SLURM_CPUS_PER_TASK:-20}

# Paths
SIF_PATH="./nextflow-engine.sif"
WORK_DIR=$(pwd)

# Execute Nextflow pipeline inside the container
singularity exec \
    --bind ${WORK_DIR}:/data \
    ${SIF_PATH} \
    nextflow run main.nf \
        --max_cpus ${NCPU} \
        --max_memory '40.GB' \
        -profile local \
        -resume

echo "Workflow finished successfully at $(date)"
```

Submit the job to Slurm:
```bash
sbatch submit_nextflow.sh
```

---

## Troubleshooting & Best Practices

1. **`Error: Unable to access jarfile`**:
   This issue is resolved by setting `ENV NXF_HOME=/opt/nextflow_home` and executing `RUN nextflow -version` inside the Dockerfile during the build phase.
2. **Missing `ps` command**:
   Without `procps`, Nextflow cannot query process status and will abort. Ensure `procps` is included in `apt-get install`.
3. **Mounting Storage Paths**:
   Always use `--bind /your/scratch/path:/data` with Singularity so Nextflow can access input FASTQ files, reference genomes, and write output files.
