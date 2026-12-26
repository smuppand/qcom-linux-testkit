# FastRPC_Memory_Map_Concurrency

Concurrent FastRPC mappings: WORKERS processes, each with its own DSP user session, run THREADS threads that share that session. Every thread maps, DSP-reads and unmaps distinct buffers ROUNDS times. All cycles must succeed, the workers must overlap in time, and the kernel log and remoteproc state must stay clean.

Level: concurrency. Config 2/overlay only: run it on an `image_type=overlay`
image, the base image has no FastRPC test package.

## Prerequisites

- root, a running DSP remoteproc with its `/dev/fastrpc-*` node;
- the FastRPC test package of the overlay image: `libcalculator.so` and the
  DSP skeleton `libcalculator_skel.so` (`libhap_example*` adds the DSP-side
  HAP_mmap_get check where the suite uses it);
- `libcdsprpc.so` and python3 with ctypes; the client is
  `Runner/utils/fastrpc_mmap_client.py`.

Missing prerequisites give SKIP naming the missing item. Domains and PDs
come from the `lib_fastrpc.sh` discovery; a domain that is not runnable is
listed with its reason.

## Verdict

Every case of every domain and PD step is printed as one PASS, FAIL or SKIP
line. A step also FAILs on a client hang (no report within `--timeout`), a
kernel fault block attributed to the FastRPC, SMMU or remoteproc paths in
the step's kernel log window, a DSP crash or recovery line, or a remoteproc
state change. Evidence (client logs, TSV reports, kernel windows) is kept
under `results/FastRPC_Memory_Map_Concurrency/`.

## Usage

```sh
cd Runner/suites/Multimedia/FastRPC_Memory_Map_Concurrency
./run.sh
./run.sh --domain-names cdsp --pd signed
```

| Option | YAML param | Meaning |
|---|---|---|
| `--domain-names` | `DOMAIN_NAMES` | DSP domains, space or comma separated (adsp cdsp cdsp1 gdsp0 gdsp1),             empty to test every runnable domain |
| `--pd` | `PD_MODE` | signed, unsigned or both protection domains |
| `--workers` | `WORKERS` | processes with their own DSP session, at least 2 |
| `--threads` | `THREADS` | threads sharing each session |
| `--rounds` | `ROUNDS` | map, DSP read and unmap cycles per thread |
| `--timeout` | `TIMEOUT` | bound of each domain and PD step in seconds |
