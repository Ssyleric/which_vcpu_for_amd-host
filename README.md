# 🎛️ Optimizing the processor type of the Proxmox VMs

## 🧠 Context

This guide is intended for **Proxmox VE** users who have an **AMD Ryzen Threadripper 3970X** processor (or any other CPU based on the **Zen 2** architecture) and who want to optimize the configuration of their virtual machines (VMs).

By default, Proxmox offers several types of virtual processors, but not all of them are suited to your hardware. Using an unsuited type can:

- Reduce the performance
- Prevent a VM from starting
- Create compatibility problems with some instructions

---

## ✅ Why use `x86-64-v3`?

The `x86-64-v3` profile corresponds to a level of modern instructions, **fully supported by the Zen 2 CPU** (like the Threadripper 3970X).

### Advantages of the `x86-64-v3` type:

- Compatible with all the important instructions: **AVX2, FMA, BMI1/2, ADX, etc.**
- Excellent **performance** without over-exposing the physical CPU
- Good **portability** between similar Proxmox nodes
- Avoids the problems related to the `x86-64-v4` profile (which requires **AVX-512**, not supported by Ryzen/Threadripper)

---

## 🔍 Comparison of the Proxmox processor types

| CPU type | Performance | Compatibility | Comment |
|-------------|--------------|----------------|-------------|
| `host` | ⭐⭐⭐⭐ | ⭐ | Exposes all the instructions of the physical CPU. Ideal on a single node. |
| `x86-64-v3` | ⭐⭐⭐ | ⭐⭐⭐ | Excellent compromise between performance and compatibility |
| `x86-64-v4` | ⭐⭐⭐⭐ | ❌ | Not compatible with Zen 2 (AVX-512 required) |
| `kvm64` | ⭐ | ⭐⭐⭐⭐ | Very compatible, but very limited in performance |

---

## 🧪 Instruction support of the Threadripper 3970X

CPU: **AMD Ryzen Threadripper 3970X** (32 cores / 64 threads, Zen 2)

| Instruction | Supported? |
|-------------|------------|
| SSE / SSE2 / SSE3 / SSSE3 / SSE4.1 / SSE4.2 | ✅ |
| AVX / AVX2 | ✅ |
| FMA (Fused Multiply-Add) | ✅ |
| BMI1 / BMI2 | ✅ |
| MOVBE | ✅ |
| ADX | ✅ |
| CLMUL | ✅ |
| POPCNT | ✅ |
| **AVX-512** | ❌ (absent on Ryzen/Threadripper) |

---

## ⚠️ Before modifying a VM

> **Important:**
>
> - Turn off the VM before the modification
> - Create a **backup or snapshot**
> - Then check that everything works correctly (OS, services, performance)

---

## 🛠️ Changing the processor type

### Option 1: Proxmox web interface

1. Turn off the VM
2. Go to **`VM → Hardware → Processor`**
3. Click on the ✏️ icon (edit)
4. In the **"Type"** field, choose: `x86-64-v3`
5. Save, restart the VM

---

### Option 2: Command line

```bash
qm set <vmid> -cpu x86-64-v3
