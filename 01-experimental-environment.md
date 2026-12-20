
## Experimental Environment

**Hardware**

| Component | Specification |
|---|---|
| Platform | NVIDIA Jetson Orin Nano Super Developer Kit |
| GPU Architecture | NVIDIA Ampere |
| Compute Capability | 8.7 (SM 87) |
| CPU Architecture | AArch64 |
| CPU Cores | 6 |
| System Memory | 8 GB (7.4 GiB reported by Linux) |
| Storage | 1 TB NVMe SSD |

**Software**

| Component | Version |
|---|---|
| OS | Ubuntu 22.04.5 LTS |
| Jetson Linux (L4T) | R36.4.4 |
| Linux Kernel | 5.15.148-tegra |
| CUDA | 12.6 (V12.6.68) |
| cuBLAS | 12.6.1.4 |
| GCC/G++ | 11.4.0 |
| GNU Make | 4.3 |
| Nsight Systems | 2024.5.4 |
| Nsight Compute | 2024.3.1 |
| Python | 3.10.12 |
| Pixi | 0.81.0 |

**Initial Power and Clock Configuration**

| Parameter | Configuration |
|---|---|
| Power Mode | 25 W |
| Active GPU TPCs | 4 |
| GPU Frequency Range | 306–918 MHz |
| EMC Frequency Range | 204–3199 MHz |
| CPU Frequency Range | 729.6–1344 MHz |

The initial power and clock configuration was recorded before
benchmarking. Actual operating frequencies may vary depending
on workload, power management, and thermal conditions.

**Environment Verification**

The system configuration was collected using:

```bash
./scripts/system_check.sh 2>&1 | tee system_info.txt
```

The cuBLAS installation was verified by compiling and executing
a minimal cuBLAS initialization program:

```bash
mkdir -p build
nvcc src/cublas_check.cu -o build/cublas_check -lcublas
./build/cublas_check
```

Output:

```text
cuBLAS initialized successfully.
cuBLAS version: 120601
```

The program completed successfully with exit status 0.
