# Yavuz Murat Taş

Embedded Software Engineer working on ARMv8 and RISC-V systems, RTOS internals, Linux kernel/BSP development, SoC emulation in QEMU, and compiler/verification toolchains. M.Sc. student in Computer Science and Engineering at Hacettepe University.

## Open Source Contributions

| Project | Contribution | Status | Summary |
| --- | --- | --- | --- |
| **Zephyr RTOS** | [zephyrproject-rtos/zephyr#122372](https://github.com/zephyrproject-rtos/zephyr/pull/122372) | Merged | Wait for an in-flight expiry handler in `timer_delete()` to prevent SMP use-after-free, with cross-architecture SMP regression tests (x86\_64, ARMv8, RISC-V). |
| **Linux Test Project** | [linux-test-project/ltp#1342](https://github.com/linux-test-project/ltp/pull/1342) | Merged | Open POSIX Test Suite fixes for `mmap` and `sem_unlink` conformance tests. |
| **Hugging Face Transformers** | [huggingface/transformers#49550](https://github.com/huggingface/transformers/pull/49550) | Merged | Enabled PyTorch SDPA attention backend for Decision Transformer with eager-vs-SDPA equivalence tests. |
| **Farama Minari** | [Farama-Foundation/Minari#368](https://github.com/Farama-Foundation/Minari/pull/368) | Merged | Atomic recovery from interrupted dataset downloads in `load_dataset()`. |
| **Zephyr RTOS (RFC)** | [zephyrproject-rtos/zephyr#123499](https://github.com/zephyrproject-rtos/zephyr/issues/123499) | Open (Architecture Review) | Kernel API error-reporting proposal (`k_sem_give()` and related APIs) with cross-arch code-size and instruction-count analysis. |

## Technical Focus

- **Embedded & Real-Time Systems:** ARMv8 (Cortex-A53), RISC-V, Linux kernel & device drivers, BSP/bootloaders, RTOS (Zephyr, FreeRTOS, Integrity, ARINC 653), POSIX (PSE51/PSE52), high-speed interfaces (Ethernet/DPAA, PCIe, SATA).
- **Virtualization, Toolchains & Verification:** QEMU SoC modeling, Verilator RTL co-simulation, GCC C++ toolchain customization, MISRA C, structural coverage (MC/DC), fuzzing, and automated CI/HIL pipelines.
- **GPU & Efficient AI Systems:** CUDA/SIMD acceleration, PyTorch attention backends, vision-language-action (VLA) control in simulation, and post-training quantization.
- **Quantitative & Research Infrastructure (Personal):** Python/Numba JIT backtesting engine, point-in-time market-data pipelines, and statistical validation (CSCV/PBO, bootstrap, reality check).

## Links

- **LinkedIn:** [linkedin.com/in/yavuz-murat-tas-705494226](https://www.linkedin.com/in/yavuz-murat-tas-705494226/)
- **Email:** yavuzmurattas3@gmail.com
