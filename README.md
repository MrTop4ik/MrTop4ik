# Hi there, I'm MrTop4ik 👋

I am a low-level software engineer passionate about operating systems development, kernel architecture, and x86_64 assembly. I enjoy diving deep into hardware-software interaction, memory management, and writing freestanding code from scratch.

## 🛠️ Tech Stack & Tools

- **Languages:** C (Freestanding), x86 Assembly (NASM)
- **Toolchain & Build Systems:** GCC (x86_64-elf-gcc), Linker Scripts, Makefile, GDB
- **Environments & Virtualization:** Archlinux, WSL2 (Ubuntu), QEMU, GRUB2 (Multiboot2)
- **Version Control:** Git & GitHub

---

## 🚀 Featured Project: PointerOS

My main focus is **[PointerOS](https://github.com/MrTop4ik/PointerOS)** — a 64-bit x86 hobby operating system built completely from scratch without standard libraries. 

### ⚙️ Implemented Features:
* **Core & CPU Initialization:** GDT, IDT, IST, PIT, PIC Remap, APIC (LAPIC, IOAPIC), and TSS.
* **Memory Management:** PMM, VMM, Page Attribute Table (PAT), Buddy & Slab Allocators, kmalloc / kfree.
* **Graphics & Logging:** Linear Framebuffer (LFB) with Write-Combining memory and a Backbuffer, custom Kernel Log Buffer (inspired by Linux's kring).
* **Scheduling & Concurrency:** Multithreading with a Round Robin scheduler, Spinlocks, and Mutexes.
* **Userspace:** Syscalls implementation and switching to Ring 3 (User threads execution).

### 🗺️ In Progress & Roadmap:
- [ ] **Process Isolation:** Moving from user threads to fully isolated process environments.
- [ ] **Custom File System:** Designing and integrating a native file system from scratch.

👉 *Check out the repository for source code, build instructions, and the full architectural roadmap: [MrTop4ik/PointerOS](https://github.com/MrTop4ik/PointerOS)*

---

## 📈 GitHub Stats

<p align="left">
  <img src="https://vercel.app" alt="MrTop4ik's GitHub Stats" height="180px"/>
  <img src="https://vercel.app" alt="Top Languages" height="180px"/>
</p>
