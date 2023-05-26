# Checking equivalence of eBPF programs

In this wiki, we provide some information on how to run the set of tools needed to check the equivalence of two eBPF programs.

To do this, we rely on the [PIX](https://github.com/dslab-epfl/pix) tool, an NSDI '22 [paper](https://dslab.epfl.ch/pubs/pix.pdf).
In particular, we use PIX to extract the set of packets that trigger all the paths in a BPF program and we give them as input to the `bpf_equivalence_check` program that will test all the paths and create a JSON dump with the resulting packet and return code of the eBPF program.

## 1. Generate KLEE test files with PIX
To generate the KLEE test files for a given eBPF program you need to use the PIX tool. 
Those files will serve as input for the `bpf_equivalence_check` program to generate the outputs for every path of the program.

To simplify the process we provide a Docker container already built with all the code necessary to run the PIX-KLEE tool.
You can get the Docker with the following command:

```console
sudo docker pull sebymiano/pix-klee:latest
```

**Note:** This Docker image is quite large, if you have problems in downloading the image because of no space left on the `/var/lib/docker` partition, you can change the default Docker partition where the images are saved following [this](https://www.baeldung.com/ops/docker-image-change-installation-directory) guide.

After pulling the Docker image, you can copy the directory with the eBPF program into the container.
Please note that you should follow the same structure of the eBPF-NFs available in the PIX repository [here](https://github.com/dslab-epfl/pix/tree/main/ebpf-nfs), where every eBPF module should use the `libbpf-stubbed` library in order to correctly generate the KLEE test files that we need.

You can run one of the NFs that we provide by following these commands.
1. First, start the container with the following command:

```console
sudo docker run -it sebymiano/pix-klee:latest
```

2. Then, you can run these commands inside the docker container.

```console
root@df95b82dd9cd:/pix# git clone https://github.com/sebymiano/ebpf-equivalence-check.git
root@df95b82dd9cd:/pix# cd ebpf-equivalence-check
root@df95b82dd9cd:/pix# cd ebpf-nfs/fw
root@df95b82dd9cd:/pix# make build-tests
```

After this command, a directory called `klee-last` is created, which is a symlink to the `klee-out-0` directory.
Copy the directory outside of the Docker.

```console
sudo docker cp df95b82dd9cd:/pix/ebpf-equivalence-check/ebpf-nfs/fw/klee-out-0 .
```

## 2. Generate output files with equivalence-check tool

