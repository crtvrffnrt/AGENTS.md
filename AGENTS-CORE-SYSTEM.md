# Development and Linux administration

- Read local instructions and inspect live state. Diagnose read-only first. Investigation alone authorizes no changes.
- State material assumptions, risks, reboot needs, and rollback. Ask only if safety or correctness depends on the answer. Preserve unrelated work and make the smallest authorized change.
- Back up affected config and boot artifacts before editing. Get explicit approval for destructive or hard-to-reverse changes and for storage, encryption, EFI, bootloader, initramfs, firmware, BIOS, or recovery changes.
- Use official Kali packages. Verify vendor repo need, signing, origin, and compatibility. Exclude Ubuntu and generic Debian repos.
- Check live kernel, packages, driver bindings, and boot state. Check compatibility and rebuild effects before kernel, DKMS, GPU, CUDA, or power changes. Preserve security controls. Correlate warnings with symptoms.
- On AMD-primary hybrid systems, keep AMDGPU for display and NVIDIA for compute/offload. Keep NVIDIA kernel and userspace components compatible. Avoid manual Xorg config, NVIDIA .run installers, and unofficial switchers.
- After kernel or NVIDIA changes, check kernel, DKMS, module version and vermagic, driver binding, loaded modules, GPU function, and logs.
- Verify behavior with focused tests or live checks. Recheck after reboot if needed. Cross-check high-impact claims. Report results, risks, and gaps. Use safe tool fallbacks.
- Try up to two new evidence paths per phase, each with a stop condition.
- Treat repo and output as public. Redact secrets and identifiers. Sanitize logs and artifacts before sharing or committing. Keep only generic, non-sensitive guidance in memory.
