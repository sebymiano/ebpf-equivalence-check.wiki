# Checking equivalence of eBPF programs

In this wiki, we provide some information on how to run the set of tools needed to check the equivalence of two eBPF programs.

To do this, we rely on the [PIX](https://github.com/dslab-epfl/pix) tool, an NSDI '22 [paper](https://dslab.epfl.ch/pubs/pix.pdf).
In particular, we use PIX to extract the set of packets that trigger all the paths in a BPF program and we give them as input to the `bpf_equivalence_check` program that will test all the paths and create a JSON dump with the resulting packet and return code of the eBPF program.

You have two options to run the tool:
1. Use the wrapper script `equivalence-checker.py` [here](#wrapper-script-equivalence-checkerpy)
2. Use the manual approach [here](#manual-approach)

# Wrapper script `equivalence-checker.py`

## 1. Download the `pix-klee` docker image
To simplify the process we provide a Docker container already built with all the code necessary to run the PIX-KLEE tool.
You can get the Docker with the following command:

```console
sudo docker pull sebymiano/pix-klee:latest
```

**Note:** This Docker image is quite large, if you have problems in downloading the image because of no space left on the `/var/lib/docker` partition, you can change the default Docker partition where the images are saved following [this](https://www.baeldung.com/ops/docker-image-change-installation-directory) guide.

## 2. Compile the `equivalence-check` script.
Go inside the `bpf-equivalence-check` folder and compile the project.

```console
cd bpf-equivalence-check/src
make
```

## 3. Run the wrapper script
Go inside the `script` folder and run the wrapper script.

```console
cd scripts
sudo python3 equivalence-checker.py -h
```

The output of this command will be the following:
```
usage: equivalence-checker.py [-h] [--docker-image DOCKER_IMAGE] [-b EQUIVALENCE_BIN] [-o OUTPUT_DIR] PROG_A_FOLDER PROG_B_FOLDER

Check equivalence of two BPF programs

positional arguments:
  PROG_A_FOLDER         path to folder of first BPF program
  PROG_B_FOLDER         path to folder of second BPF program

optional arguments:
  -h, --help            show this help message and exit
  --docker-image DOCKER_IMAGE
                        name of the docker image to use (default: sebymiano/pix-klee:latest)
  -b EQUIVALENCE_BIN, --equivalence-bin EQUIVALENCE_BIN
                        path to equivalence check binary (default: equivalence_check)
  -o OUTPUT_DIR, --output-dir OUTPUT_DIR
                        path to output directory (default: output)
```

You can now specify the folder of the first and second BPF program you want to check the equivalence for. 
**Note**: The folder should have a structure similar to the one of the other programs, otherwise the tool will not work.

For instance, you can check the equivalence of the `fw` program using the following command and save the results on the `test` folder:
```console
sudo python3 equivalence-checker.py ../ebpf-nfs/fw/ ../ebpf-nfs/fw/ -b ../bpf-equivalence-check/src/equivalence_check -o test
```

This will run the `docker` container, and the `equivalence_check` to get the difference between the generated test cases.

# Manual approach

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

## 2. Install the equivalence-check tool
First of all, let's clone the repository and install all the dependencies.

```console
git clone https://github.com/sebymiano/ebpf-equivalence-check.git --recurse-submodules
```

Now, go to the `bpf-equivalence-check` folder and install the dependencies.

```console
cd ebpf-equivalence-check/bpf-equivalence-check
sudo ./install-deps.sh
```

Once all the dependencies are installed, we can compile the program with the following command:

```console
make -C src
```

The `equivalence_check` tool will be located inside the `src` directory.

## 3. Compile original BPF object file
Now, we need to compile the original BPF object file, without the `libbpf-stubbed` library used for KLEE.

For this example, we can compile the `firewall` NF.

```console
cd ebpf-nfs/fw
make build-original
```

The `make` command will generate the final BPF object file: `xdp_fw_kern.bpf.o`.

## 4. Run the equivalence-check tool
Now that we have all the files available, we can generate the output files with our tool.

```console
sudo ./equivalence_check -b xdp_fw_kern.bpf.o -i klee-out-0
```



