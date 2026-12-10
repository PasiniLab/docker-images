# PasiniLab singularity images
 
Software images for the PasiniLab bioinformatics pipelines.
 
Each folder contains one image (`Dockerfile` + `environment.yml`):
 
| Folder      | Image                                        | Used by           |
|-------------|----------------------------------------------|-------------------|
| `chipseq/`  | `ghcr.io/pasinilab/docker-images/chipseq`    | ChIPseq_Nextflow  |
| `rnaseq/`   | `ghcr.io/pasinilab/docker-images/rnaseq`     | RNAseq_Nextflow   |
 
A GitHub Action builds every image on each push to `main` and publishes it to the GitHub Container Registry.

 
### Docker
```bash
docker pull ghcr.io/pasinilab/docker-images/chipseq:main
```
 
### Singularity
```bash
singularity pull chipseq.sif docker://ghcr.io/pasinilab/docker-images/chipseq:main
```
 
### Nextflow
```groovy
process {
    container = 'docker://ghcr.io/pasinilab/docker-images/chipseq:main'
}
singularity {
    enabled    = true
    autoMounts = true
}
```
 
For reproducible runs, pin a version tag (e.g. `:1.0.0`) instead of `:main`.
