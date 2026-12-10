FROM mambaorg/micromamba:1.5.10-jammy

# Install everything into the micromamba "base" env: /opt/conda/bin is already
# on PATH, so tools work with `singularity exec` without any activation step.
COPY --chown=$MAMBA_USER:$MAMBA_USER environment.yml /tmp/environment.yml

RUN micromamba install -y -n base -f /tmp/environment.yml \
    && micromamba clean --all --yes \
    && rm /tmp/environment.yml

# Make sure PATH is set even when the micromamba entrypoint is bypassed
# (Singularity/Apptainer and Nextflow ignore the Docker ENTRYPOINT).
ENV PATH=/opt/conda/bin:$PATH
