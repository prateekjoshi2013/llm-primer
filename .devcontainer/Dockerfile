FROM continuumio/miniconda3:latest

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Copy environment file
COPY environment.yml /tmp/environment.yml

# Create conda environment
RUN conda env create -f /tmp/environment.yml && \
    conda clean -afy

# Make conda environment the default
RUN echo "conda activate myenv" >> ~/.bashrc

# Add conda environment to PATH
ENV PATH="/opt/conda/envs/myenv/bin:$PATH"