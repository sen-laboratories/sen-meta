# Technical Specification: `sensei-hw` (Hardware & Driver Datasheet Enricher)

**Version:** 1.0  
**License:** MIT (all bundled lookup tables use MIT, BSD-2/3-Clause, ISC, or Apache-2.0 sources)  
**Target Platforms:** Haiku / SENryu (native BFS) & Linux / Hokku (xattr + `BQuery`)  
**Implementation Language:** C++20  

---

## 1. Overview & Architectural Principles

`sensei-hw` is a deterministic, offline-first enrichment and cross-linking plugin for the **sensei** framework. It is designed to ingest large engineering corpora—such as 30,000+ semiconductor datasheets, register reference manuals, and errata sheets—extract structured hardware identifiers, resolve them against permissive BSD/MIT/Apache-licensed hardware tables, and materialize a navigable hardware architecture graph directly in the filesystem.

### Core Design Principles
* **Zero-AI Fast Path:** Core extraction, PCI/DeviceTree/SVD/PVR resolution, and architectural cross-linking run deterministically in native C++20 without LLM calls or cloud dependencies.
* **Technical vs. Semantic Typing (`BEOS:TYPE` vs. `META:TYPE`):** Source PDFs retain `BEOS:TYPE = application/pdf` (preserving `toji` rendering and PDF outline extraction) and receive `META:TYPE = document/x-vnd.sen-labs.document.datasheet`.
* **Two-Tier Entity/Document Split:** Architectural metadata and silicon relations live on lightweight logical entities in `Hardware/`. Concrete PDFs live in `Datasheets/` and attach via `documents` relations—preventing an $N \times M$ link explosion across multi-volume documentation.
* **Cross-Platform Portability:** Pure C++20 + POSIX / Haiku Storage Kit (no `BNetworkRoster` dependency) so it compiles identically on Haiku/SENryu and Linux/Hokku.

---

## 2. Filesystem Layout & Indexed BFS Attributes

### 2.1 Library Folders
* **`Hardware/`** — Logical silicon entities (`cpu`, `gpu`, `chipset`, `soc`, `mcu`, `peripheral-ip`). Opening launches **Shoji** with the matching semantic template.
* **`Datasheets/`** — Concrete vendor PDFs, HTML, or Markdown manuals (`META:TYPE = document/x-vnd.sen-labs.document.datasheet`). Opening launches **`toji`** (or default PDF viewer).

### 2.2 Indexed BFS Attributes

| Attribute Name | BFS Type | Applies To | Indexed? | Example / Notes |
| :--- | :--- | :--- | :--- | :--- |
| `META:TYPE` | `B_STRING_TYPE` | Both | **Yes** | `document/x-vnd.sen-labs.document.datasheet` or `entity/x-vnd.sen-labs.entity.cpu` |
| `SEN:HW_VENDOR` | `B_STRING_TYPE` | Both | **Yes** | `"Intel Corporation"`, `"Rockchip"`, `"IBM"`, `"NXP / Freescale"` |
| `SEN:HW_CODENAME` | `B_STRING_TYPE` | Both | **Yes** | `"Raptor Lake"`, `"Zen 5"`, `"G4 / Apollo"`, `"POWER9"` |
| `SEN:HW_PART_NUMBER` | `B_STRING_TYPE` | Both | **Yes** | Normalized silicon part (`"STM32H723"`, `"RK3588"`, `"MPC7457"`) |
| `SEN:HW_ARCH` | `B_STRING_TYPE` | Entity | **Yes** | Microarchitecture (`"Raptor Cove"`, `"Cortex-A76"`, `"e6500"`) |
| `SEN:HW_CORE` | `B_STRING_TYPE` | Entity | **Yes** | Core IP (`"Cortex-M7"`, `"SiFive U74"`, `"PowerPC 7450"`) |
| `SEN:HW_ISA` | `B_STRING_TYPE` | Both | **Yes** | `x86`, `x86_64`, `ARM32`, `ARM64`, `RISC_V`, `PowerPC`, `PowerPC64` |
| `SEN:HW_ISA_EXT` | `B_STRING_TYPE` | Entity | No | ISA profile/extensions (`"ARMv8.2-A"`, `"RV64GC"`, `"PowerISA 3.0B"`) |
| `SEN:HW_BIT_WIDTH` | `B_INT32_TYPE` | Both | **Yes** | `16`, `32`, `64` |
| `SEN:HW_ENDIANNESS` | `B_STRING_TYPE` | Entity | No | `"LE"`, `"BE"`, `"Bi"` (critical for PowerPC/MIPS driver work) |
| `SEN:HW_SIMD` | `B_STRING_TYPE` | Entity | No | `"AVX-512"`, `"NEON"`, `"AltiVec/VMX"`, `"VSX"` |
| `SEN:HW_SOCKET` | `B_STRING_TYPE` | Entity | **Yes** | `"LGA 1700"`, `"AM5"`, `"PCIe 5.0 x16"`, `"OpenCAPI"` |
| `SEN:PCI_VENDOR` | `B_STRING_TYPE` | Both | **Yes** | 4-char uppercase hex (`"8086"`, `"1002"`, `"10DE"`) |
| `SEN:PCI_DEVICES` | `B_STRING_TYPE` | Both | **Yes** | Comma-separated uppercase hex IDs (`"A700,A780"`) |
| `SEN:DT_COMPATIBLE` | `B_STRING_TYPE` | Both | **Yes** | DeviceTree / Open Firmware strings (`"rockchip,rk3588"`, `"fsl,MPC8548"`) |
| `SEN:PPC_PVR` | `B_STRING_TYPE` | Both | **Yes** | Upper 16-bit PowerPC Processor Version Register hex (`"8002"`, `"004E"`) |
| `SEN:SVD_REF` | `B_STRING_TYPE` | Entity | No | CMSIS-SVD reference (`"STMicro/STM32H723.svd"`) |
| `SEN:DOC_NUMBER` | `B_STRING_TYPE` | Datasheet | **Yes** | Vendor document ID (`"743844"`, `"RM0468"`, `"MPC7450UM"`) |
| `SEN:DOC_REV` | `B_STRING_TYPE` | Datasheet | No | Revision string (`"004"`, `"Rev 5"`) |
| `SEN:DOC_KIND` | `B_STRING_TYPE` | Datasheet | **Yes** | `datasheet`, `register_reference`, `specification_update_errata`, `programming_manual` |
| `SEN:DOC_VOLUME` | `B_STRING_TYPE` | Datasheet | No | `"Vol 1"`, `"Part 1"` |
| `SEN:HW_HASH` | `B_STRING_TYPE` | Datasheet | No | File size + mtime fingerprint for idempotent batch re-runs |
| `SEN:HW_ENRICH_STATUS` | `B_STRING_TYPE` | Datasheet | **Yes** | `"enriched"`, `"partial"`, `"unmatched"` |

### 2.3 Post-Install BFS Index Setup
```sh
mkindex -t string META:TYPE
mkindex -t string SEN:HW_VENDOR
mkindex -t string SEN:HW_CODENAME
mkindex -t string SEN:HW_PART_NUMBER
mkindex -t string SEN:HW_ISA
mkindex -t int    SEN:HW_BIT_WIDTH
mkindex -t string SEN:PCI_VENDOR
mkindex -t string SEN:PCI_DEVICES
mkindex -t string SEN:DT_COMPATIBLE
mkindex -t string SEN:PPC_PVR
mkindex -t string SEN:DOC_NUMBER
mkindex -t string SEN:DOC_KIND
mkindex -t string SEN:HW_ENRICH_STATUS
```

---

## 3. Permissive Lookup Modules

All compiled lookup tables live in `/boot/system/data/sen/hw/` (with user overrides in `~/config/settings/SEN/hw/`).

### 3.1 Module 1: PCI / x86 & Discrete Silicon (`PciIdsIndex`)
* **Reference Implementation:** See **[Appendix A](#appendix-a-pciidsindexhpp-c20)**.
* **Data Sources:**
  * `pci.ids` — Upstream PCI ID Repository (`pci-ids.ucw.cz`) / FreeBSD `share/misc/pci_vendors` (**BSD-3-Clause** branch of dual BSD-3/GPLv2+).
  * `hw_arch.json` — Curated SEN x86/GPU architecture seed (**MIT**). See **[Appendix D.2](#d2-x86-architecture-seed-hw_archjson)**.
* **Capabilities:** $O(1)$ resolution of 16-bit PCI Vendor IDs and Device IDs (`8086:A780` $\rightarrow$ *Intel Raptor Lake-S GT1 [UHD Graphics 770]*), classifying devices into `CPU`, `GPU`, or `Chipset` and linking compatible chipsets/sockets.

### 3.2 Module 2: ARM / RISC-V SoCs & Embedded MCUs (`EmbeddedHwIndex`)
* **Reference Implementation:** See **[Appendix B](#appendix-b-embeddedhwindexhpp-c20)**.
* **Data Sources:**
  * `dt_compat.tsv` — Build-time compiled from **Zephyr RTOS** (`dts/bindings/`, **Apache-2.0**) and **FreeBSD** (`sys/contrib/device-tree`, **BSD-2-Clause**).
  * `svd_catalog.tsv` — Build-time compiled from **`cmsis-svd-data`** (**Apache-2.0** repo, strictly filtered at build time to BSD/MIT/Apache-2.0 vendor directories only).
  * `soc_arch.json` — Curated ARM/RISC-V core-to-ISA seed (**MIT**).
* **Capabilities:** Exact DeviceTree `compatible` lookup (`rockchip,rk3588`, `starfive,jh7110`), longest-prefix MCU part matching (`STM32H723ZGT6` $\rightarrow$ `STM32H723`), and automatic `SoC` $\xrightarrow{\text{integrates}}$ `PeripheralIP` linking.

### 3.3 Module 3: PowerPC / OpenPOWER (`PowerPcHwIndex`)
* **Reference Implementation:** See **[Appendix C](#appendix-c-powerpchwindexhpp-c20)**.
* **Data Sources:**
  * `ppc_pvr.tsv` — Build-time compiled from **FreeBSD** (`sys/powerpc/include/spr.h`, `sys/powerpc/powerpc/cpu.c`) and **NetBSD** (`sys/arch/powerpc/include/spr.h`) (**BSD-2-Clause / BSD-3-Clause**).
  * `ppc_arch.json` — Curated SEN PowerPC/OpenPOWER lineage seed (**MIT**), covering Classic 32-bit AIM/Freescale (`603e`, `750/G3`, `74xx/G4`), Book-E / QorIQ (`e500`, `e5500`, `e6500`), and 64-bit OpenPOWER (`970/G5`, `POWER8`, `POWER9`, `POWER10`). See **[Appendix D.3](#d3-powerpc-architecture-seed-ppc_archjson)**.
* **How PowerPC Identification Works:**
  * **Processor Version Register (PVR):** Every PowerPC CPU exposes a 32-bit `PVR` (`mfspr rD, 287`), where the upper 16 bits uniquely identify the processor core/family (e.g., `0x8002` = MPC7457 G4, `0x003C` = IBM 970FX G5, `0x004E` = IBM POWER9, `0x8024` = Freescale e6500). Datasheets and errata routinely list these PVR values in their front-matter tables.
  * **Open Firmware / DeviceTree `compatible` Strings:** PowerPC systems (Apple PowerMac, Pegasos, Freescale QorIQ, OpenPOWER/OPAL) pioneered Open Firmware device trees (`ibm,power9`, `fsl,T4240`, `PowerPC,G4`).
  * **Endianness & SIMD Semantics:** Automatically populates `SEN:HW_ENDIANNESS` (`BE`, `LE`, `Bi`) and `SEN:HW_SIMD` (`AltiVec/VMX`, `VSX`, `SPE`), which are essential for driver engineers porting between classic big-endian PPC and modern little-endian OpenPOWER (`ppc64le`).

---

## 4. Unified Four-Stage Extraction & Linking Pipeline

```text
PDF Front-Matter (Pages 1–3 + TOC)
  ├── PCI VID:DID found?          ──▶ PciIdsIndex (BSD pci.ids)       ──▶ CPU / GPU / Chipset
  ├── DT compatible / SoC ID?     ──▶ EmbeddedHwIndex (dt_compat)     ──▶ SoC / PeripheralIP
  ├── MCU part number found?      ──▶ EmbeddedHwIndex (svd_catalog)   ──▶ MCU (Core + ISA)
  ├── PVR hex / PPC part / OF DT? ──▶ PowerPcHwIndex (BSD ppc_pvr)    ──▶ PowerPC CPU / SoC
  └── Codename / Core string?     ──▶ *_arch.json seeds               ──▶ ISA, BitWidth, Lineage
                                                  │
                                                  ▼
                         Upsert Hardware/ Entity + Materialize Relations
```

### Stage 1: Fast Front-Matter & Identifier Extraction
* Uses `poppler-cpp` (or `mupdf`) to read only **pages 1–3** and TOC/Device-ID tables (keeping latency to 10–20 ms per PDF).
* Applies deterministic regex matchers for:
  * **Vendor Document IDs:** Intel (`Document Number:\s*(\d{5,7})`), AMD (`Publication\s*#\s*(\d{5})`), ARM (`ARM DDI\s*(\d{4}[A-Z])`), ST (`(RM|DS|ES)\d{4}`), Freescale/NXP (`(MPC\d{4}[A-Z]*|T\d{4}|P\d{4})`), IBM (`(POWER[789]|POWER10|PPC970[A-Z]*)`).
  * **Hardware IDs:** PCI `VID:DID`, DeviceTree `vendor,device`, and PowerPC `PVR` (`PVR[:\s=]+0x([0-9A-Fa-f]{4})`).

### Stage 2: Multi-Module Table Resolution
All three lookup modules run in sequence—allowing hybrid platforms (e.g., a Freescale QorIQ PowerPC SoC with PCIe Root Complexes and DeviceTree bindings, or an ARM64 SoC with PCIe) to combine attributes cleanly.

### Stage 3: Entity Upsert & Deduplication (`Hardware/`)
Queries `Hardware/` via `BQuery` on `SEN:HW_VENDOR` + `SEN:HW_CODENAME` (or `SEN:HW_PART_NUMBER` / `SEN:PPC_PVR` / `SEN:PCI_VENDOR`). Existing entities are merged in-place without duplicating nodes.

### Stage 4: Relation Materialization & Revision Chaining
* **`DocumentsHardware`** (`documents` $\leftrightarrow$ `documented_by`): Connects each PDF to its logical hardware entity with `volume` metadata.
* **`HardwareCompatibility`** (`compatible_with`), **`HardwareComposition`** (`integrates` $\leftrightarrow$ `integrated_in`), and **`ArchitectureSuccession`** (`succeeds` $\leftrightarrow$ `succeeded_by`): Materialized from `*_arch.json` and DeviceTree child IP lists.
* **`DocumentSupersession`** (`supersedes` $\leftrightarrow$ `superseded_by`): Groups PDFs sharing `SEN:DOC_NUMBER` by `SEN:DOC_REV` (`revision_update`) and links errata sheets sharing `SEN:HW_CODENAME` / `SEN:HW_PART_NUMBER` (`errata_for`).

---

## 5. Scaling to 30,000+ Datasheets (Batch Mode)

* **Single-Load Read-Only Indexes:** `PciIdsIndex`, `EmbeddedHwIndex`, and `PowerPcHwIndex` load once at startup (~11 MB total RAM) and are shared read-only across a `std::jthread` worker pool.
* **Idempotency:** Checks `SEN:HW_HASH` (file size + mtime) before parsing; unchanged PDFs are skipped unless `--force` is passed.
* **Two-Pass Linking:** Pass 1 (parallel) extracts attributes and upserts `Hardware/` entities. Pass 2 (single-threaded indexed `BQuery`) materializes all cross-component and revision relations without race conditions.
* **Unmatched Fallback Queue:** Unresolved PDFs are tagged `SEN:HW_ENRICH_STATUS = "unmatched"` so engineers can filter them in Akita and optionally route only that tail to `senpai` (local AI) or extend `*_arch.json`.

---

## Appendix: C++20 Reference Implementations & Schema Seeds

### Appendix A: `PciIdsIndex.hpp` (C++20)
*Referenced from [Section 3.1](#31-module-1-pci--x86--discrete-silicon-pciidsindex).*

```cpp
// PciIdsIndex.hpp — MIT License (parses BSD-3-Clause pci.ids)
#pragma once

#include <charconv>
#include <cstdint>
#include <filesystem>
#include <fstream>
#include <optional>
#include <string>
#include <string_view>
#include <unordered_map>

namespace sen::hw {

struct PciDeviceInfo {
    uint16_t vendorId{};
    uint16_t deviceId{};
    std::string vendorName;
    std::string deviceName;
};

class PciIdsIndex {
public:
    bool LoadFromFile(const std::filesystem::path& path) {
        std::ifstream file(path);
        if (!file.is_open())
            return false;

        uint16_t currentVendor = 0;
        std::string line;

        while (std::getline(file, line)) {
            std::string_view sv(line);
            if (sv.empty() || sv.starts_with('#'))
                continue;

            // PCI class definitions start with "C " at the end of pci.ids
            if (sv.starts_with("C "))
                break;

            // Vendor line: "8086  Intel Corporation"
            if (!sv.starts_with('\t') && sv.size() >= 6) {
                if (auto vid = ParseHex16(sv.substr(0, 4))) {
                    currentVendor = *vid;
                    fVendors.emplace(currentVendor, std::string(TrimLeft(sv.substr(4))));
                }
            }
            // Device line: "\ta780  Raptor Lake-S GT1 [UHD Graphics 770]"
            else if (sv.starts_with('\t') && !sv.starts_with("\t\t") && sv.size() >= 7) {
                if (auto did = ParseHex16(sv.substr(1, 4))) {
                    fDevices.emplace(MakeKey(currentVendor, *did),
                        std::string(TrimLeft(sv.substr(5))));
                }
            }
        }
        return !fVendors.empty();
    }

    [[nodiscard]] std::optional<std::string_view> LookupVendor(uint16_t vendorId) const {
        if (auto it = fVendors.find(vendorId); it != fVendors.end())
            return it->second;
        return std::nullopt;
    }

    [[nodiscard]] std::optional<PciDeviceInfo> LookupDevice(
        uint16_t vendorId, uint16_t deviceId) const {
        auto vit = fVendors.find(vendorId);
        auto dit = fDevices.find(MakeKey(vendorId, deviceId));
        if (vit == fVendors.end() || dit == fDevices.end())
            return std::nullopt;

        return PciDeviceInfo{
            .vendorId   = vendorId,
            .deviceId   = deviceId,
            .vendorName = vit->second,
            .deviceName = dit->second
        };
    }

private:
    static constexpr uint32_t MakeKey(uint16_t vid, uint16_t did) noexcept {
        return (static_cast<uint32_t>(vid) << 16) | did;
    }

    static std::optional<uint16_t> ParseHex16(std::string_view hex) noexcept {
        uint16_t value = 0;
        auto [ptr, ec] = std::from_chars(hex.data(), hex.data() + hex.size(), value, 16);
        if (ec != std::errc{} || ptr != hex.data() + hex.size())
            return std::nullopt;
        return value;
    }

    static constexpr std::string_view TrimLeft(std::string_view sv) noexcept {
        const auto pos = sv.find_first_not_of(" \t");
        return (pos == std::string_view::npos) ? std::string_view{} : sv.substr(pos);
    }

    std::unordered_map<uint16_t, std::string> fVendors;
    std::unordered_map<uint32_t, std::string> fDevices;
};

} // namespace sen::hw
```

---

### Appendix B: `EmbeddedHwIndex.hpp` (C++20)
*Referenced from [Section 3.2](#32-module-2-arm--risc-v-socs--embedded-mcus-embeddedhwindex).*

```cpp
// EmbeddedHwIndex.hpp — MIT License
// Loads build-time compiled TSV tables from BSD/Apache-2.0 DeviceTree & CMSIS-SVD sources.
#pragma once

#include <algorithm>
#include <cctype>
#include <charconv>
#include <cstdint>
#include <filesystem>
#include <fstream>
#include <optional>
#include <ranges>
#include <string>
#include <string_view>
#include <unordered_map>
#include <vector>

namespace sen::hw {

struct DtDeviceInfo {
    std::string compatible;    // e.g., "rockchip,rk3588"
    std::string vendor;        // e.g., "Rockchip"
    std::string partName;      // e.g., "RK3588"
    std::string componentKind; // "soc" | "cpu" | "gpu" | "peripheral"
    std::string isa;           // "ARM64" | "ARM32" | "RISC_V"
    int32_t bitWidth{0};       // 32 or 64
    std::vector<std::string> integratedCompatibles;
};

struct SvdMcuInfo {
    std::string partPrefix;    // e.g., "STM32H723"
    std::string vendor;        // e.g., "STMicroelectronics"
    std::string core;          // e.g., "Cortex-M7" or "RV32IMAC"
    std::string isa;           // "ARM32" | "RISC_V"
    int32_t bitWidth{32};
    std::string svdRef;        // e.g., "STMicro/STM32H723.svd"
};

class EmbeddedHwIndex {
public:
    // TSV: compatible \t vendor \t partName \t kind \t isa \t bitWidth \t child1,child2
    bool LoadDeviceTreeTable(const std::filesystem::path& tsvPath) {
        std::ifstream file(tsvPath);
        if (!file.is_open())
            return false;

        std::string line;
        while (std::getline(file, line)) {
            std::string_view sv(line);
            if (sv.empty() || sv.starts_with('#'))
                continue;

            auto cols = Split(sv, '\t');
            if (cols.size() < 6)
                continue;

            DtDeviceInfo info{
                .compatible    = std::string(cols[0]),
                .vendor        = std::string(cols[1]),
                .partName      = std::string(cols[2]),
                .componentKind = std::string(cols[3]),
                .isa           = std::string(cols[4]),
                .bitWidth      = ParseInt32(cols[5]).value_or(0)
            };

            if (cols.size() >= 7 && !cols[6].empty()) {
                for (auto child : Split(cols[6], ','))
                    info.integratedCompatibles.emplace_back(child);
            }

            if (auto partKey = Normalize(info.partName); !partKey.empty())
                fDtByPart.emplace(std::move(partKey), info.compatible);

            auto key = info.compatible;
            fDtByCompat.emplace(std::move(key), std::move(info));
        }
        return !fDtByCompat.empty();
    }

    // TSV: partPrefix \t vendor \t core \t isa \t bitWidth \t svdRef
    bool LoadSvdCatalog(const std::filesystem::path& tsvPath) {
        std::ifstream file(tsvPath);
        if (!file.is_open())
            return false;

        std::string line;
        while (std::getline(file, line)) {
            std::string_view sv(line);
            if (sv.empty() || sv.starts_with('#'))
                continue;

            auto cols = Split(sv, '\t');
            if (cols.size() < 6)
                continue;

            SvdMcuInfo info{
                .partPrefix = Normalize(cols[0]),
                .vendor     = std::string(cols[1]),
                .core       = std::string(cols[2]),
                .isa        = std::string(cols[3]),
                .bitWidth   = ParseInt32(cols[4]).value_or(32),
                .svdRef     = std::string(cols[5])
            };

            auto key = info.partPrefix;
            fSvdByPrefix.emplace(std::move(key), std::move(info));
        }
        return !fSvdByPrefix.empty();
    }

    [[nodiscard]] std::optional<DtDeviceInfo> LookupCompatible(std::string_view compat) const {
        if (auto it = fDtByCompat.find(std::string(compat)); it != fDtByCompat.end())
            return it->second;
        return std::nullopt;
    }

    [[nodiscard]] std::optional<DtDeviceInfo> LookupSocByPart(std::string_view partName) const {
        auto it = fDtByPart.find(Normalize(partName));
        if (it == fDtByPart.end())
            return std::nullopt;
        return LookupCompatible(it->second);
    }

    // Longest-prefix match: "STM32H723ZGT6" -> "STM32H723"
    [[nodiscard]] std::optional<SvdMcuInfo> LookupMcuByPart(std::string_view partNumber) const {
        const std::string norm = Normalize(partNumber);
        for (size_t len = norm.size(); len >= 4; --len) {
            if (auto it = fSvdByPrefix.find(norm.substr(0, len)); it != fSvdByPrefix.end())
                return it->second;
        }
        return std::nullopt;
    }

private:
    static std::string Normalize(std::string_view sv) {
        std::string out;
        out.reserve(sv.size());
        for (unsigned char c : sv) {
            if (std::isalnum(c))
                out.push_back(static_cast<char>(std::toupper(c)));
        }
        return out;
    }

    static std::optional<int32_t> ParseInt32(std::string_view sv) noexcept {
        int32_t value = 0;
        auto [ptr, ec] = std::from_chars(sv.data(), sv.data() + sv.size(), value);
        if (ec != std::errc{} || ptr != sv.data() + sv.size())
            return std::nullopt;
        return value;
    }

    static std::vector<std::string_view> Split(std::string_view sv, char delim) {
        std::vector<std::string_view> parts;
        size_t start = 0;
        while (start <= sv.size()) {
            const size_t pos = sv.find(delim, start);
            if (pos == std::string_view::npos) {
                parts.push_back(sv.substr(start));
                break;
            }
            parts.push_back(sv.substr(start, pos - start));
            start = pos + 1;
        }
        return parts;
    }

    std::unordered_map<std::string, DtDeviceInfo> fDtByCompat;
    std::unordered_map<std::string, std::string>  fDtByPart;
    std::unordered_map<std::string, SvdMcuInfo>   fSvdByPrefix;
};

} // namespace sen::hw
```

---

### Appendix C: `PowerPcHwIndex.hpp` (C++20)
*Referenced from [Section 3.3](#33-module-3-powerpc--openpower-powerpchwindex).*

```cpp
// PowerPcHwIndex.hpp — MIT License
// Loads build-time compiled PVR & Open Firmware tables from FreeBSD/NetBSD BSD-licensed sources.
#pragma once

#include <cctype>
#include <charconv>
#include <cstdint>
#include <filesystem>
#include <fstream>
#include <optional>
#include <string>
#include <string_view>
#include <unordered_map>
#include <vector>

namespace sen::hw {

enum class Endianness : uint8_t {
    Big,
    Little,
    BiEndian
};

struct PpcCpuInfo {
    uint16_t pvrVersion{};      // Upper 16 bits of 32-bit PVR (e.g., 0x8002 for MPC7457)
    std::string vendor;         // e.g., "Motorola / Freescale", "IBM", "NXP"
    std::string modelName;      // e.g., "MPC7457", "POWER9", "PowerPC 970FX"
    std::string codename;       // e.g., "Apollo 7", "Nimbus", "G5"
    std::string core;           // e.g., "G4 (7450)", "e6500", "POWER9"
    std::string isa;            // "PowerPC" (32-bit) | "PowerPC64" (64-bit)
    std::string isaProfile;     // e.g., "PowerPC Book-E", "PowerISA 3.0B"
    int32_t bitWidth{32};       // 32 or 64
    Endianness endianness{Endianness::Big};
    std::string simd;           // e.g., "AltiVec/VMX", "VSX", "SPE", ""
    std::string ofCompatible;   // e.g., "ibm,power9", "PowerPC,G4", "fsl,T4240"
};

class PowerPcHwIndex {
public:
    // Extract upper 16-bit processor version from a full 32-bit PVR register value
    static constexpr uint16_t ExtractPvrVersion(uint32_t fullPvr) noexcept {
        return static_cast<uint16_t>((fullPvr >> 16) & 0xFFFFu);
    }

    // TSV: pvrHex \t vendor \t model \t codename \t core \t isa \t isaProfile \t bitWidth \t endian \t simd \t ofCompat
    bool LoadPvrTable(const std::filesystem::path& tsvPath) {
        std::ifstream file(tsvPath);
        if (!file.is_open())
            return false;

        std::string line;
        while (std::getline(file, line)) {
            std::string_view sv(line);
            if (sv.empty() || sv.starts_with('#'))
                continue;

            auto cols = Split(sv, '\t');
            if (cols.size() < 11)
                continue;

            auto pvrOpt = ParseHex16(cols[0]);
            if (!pvrOpt)
                continue;

            PpcCpuInfo info{
                .pvrVersion   = *pvrOpt,
                .vendor       = std::string(cols[1]),
                .modelName    = std::string(cols[2]),
                .codename     = std::string(cols[3]),
                .core         = std::string(cols[4]),
                .isa          = std::string(cols[5]),
                .isaProfile   = std::string(cols[6]),
                .bitWidth     = ParseInt32(cols[7]).value_or(32),
                .endianness   = ParseEndianness(cols[8]),
                .simd         = std::string(cols[9]),
                .ofCompatible = std::string(cols[10])
            };

            if (auto normModel = Normalize(info.modelName); !normModel.empty())
                fByModel.emplace(std::move(normModel), info.pvrVersion);
            if (!info.ofCompatible.empty())
                fByOfCompat.emplace(info.ofCompatible, info.pvrVersion);

            fByPvr.emplace(info.pvrVersion, std::move(info));
        }
        return !fByPvr.empty();
    }

    [[nodiscard]] std::optional<PpcCpuInfo> LookupByPvr(uint16_t pvrVersion) const {
        if (auto it = fByPvr.find(pvrVersion); it != fByPvr.end())
            return it->second;
        return std::nullopt;
    }

    [[nodiscard]] std::optional<PpcCpuInfo> LookupByFullPvr(uint32_t fullPvr) const {
        return LookupByPvr(ExtractPvrVersion(fullPvr));
    }

    [[nodiscard]] std::optional<PpcCpuInfo> LookupByModel(std::string_view model) const {
        auto it = fByModel.find(Normalize(model));
        if (it == fByModel.end())
            return std::nullopt;
        return LookupByPvr(it->second);
    }

    [[nodiscard]] std::optional<PpcCpuInfo> LookupByOfCompatible(std::string_view compat) const {
        auto it = fByOfCompat.find(std::string(compat));
        if (it == fByOfCompat.end())
            return std::nullopt;
        return LookupByPvr(it->second);
    }

private:
    static std::optional<uint16_t> ParseHex16(std::string_view hex) noexcept {
        if (hex.starts_with("0x") || hex.starts_with("0X"))
            hex.remove_prefix(2);
        uint16_t value = 0;
        auto [ptr, ec] = std::from_chars(hex.data(), hex.data() + hex.size(), value, 16);
        if (ec != std::errc{} || ptr != hex.data() + hex.size())
            return std::nullopt;
        return value;
    }

    static std::optional<int32_t> ParseInt32(std::string_view sv) noexcept {
        int32_t value = 0;
        auto [ptr, ec] = std::from_chars(sv.data(), sv.data() + sv.size(), value);
        if (ec != std::errc{} || ptr != sv.data() + sv.size())
            return std::nullopt;
        return value;
    }

    static constexpr Endianness ParseEndianness(std::string_view sv) noexcept {
        if (sv == "LE") return Endianness::Little;
        if (sv == "Bi") return Endianness::BiEndian;
        return Endianness::Big;
    }

    static std::string Normalize(std::string_view sv) {
        std::string out;
        out.reserve(sv.size());
        for (unsigned char c : sv) {
            if (std::isalnum(c))
                out.push_back(static_cast<char>(std::toupper(c)));
        }
        return out;
    }

    static std::vector<std::string_view> Split(std::string_view sv, char delim) {
        std::vector<std::string_view> parts;
        size_t start = 0;
        while (start <= sv.size()) {
            const size_t pos = sv.find(delim, start);
            if (pos == std::string_view::npos) {
                parts.push_back(sv.substr(start));
                break;
            }
            parts.push_back(sv.substr(start, pos - start));
            start = pos + 1;
        }
        return parts;
    }

    std::unordered_map<uint16_t, PpcCpuInfo> fByPvr;
    std::unordered_map<std::string, uint16_t> fByModel;
    std::unordered_map<std::string, uint16_t> fByOfCompat;
};

} // namespace sen::hw
```

---

### Appendix D: LinkML Schema & Architecture Seed Snippets

#### D.1 LinkML Schema (`sen-hardware.yaml`)
```yaml
id: https://sen-labs.org/schemas/hardware
name: sen-hardware
title: SEN Computer Hardware & Technical Datasheet Ontology
imports:
  - linkml:types
  - sen-core-relations
prefixes:
  schema: http://schema.org/
  dcterms: http://purl.org/dc/terms/
  wd: http://www.wikidata.org/entity/
  wdt: http://www.wikidata.org/prop/direct/
  sen_hw: https://sen-labs.org/hardware/

default_prefix: sen_hw

classes:
  HardwareComponent:
    is_a: Entity
    class_uri: schema:ProductModel
    attributes:
      vendor:              { range: string, slot_uri: schema:manufacturer }
      model_name:          { range: string, slot_uri: schema:model, required: true }
      codename:            { range: string, slot_uri: schema:alternateName }
      microarchitecture:   { range: string }
      isa:                 { range: ISAType, slot_uri: wdt:P1068 }
      bit_width:           { range: BitWidth }
      endianness:          { range: EndiannessType }
      simd:                { range: string }
      pci_vendor_id:       { range: string }
      pci_device_ids:      { range: string, multivalued: true }
      dt_compatible:       { range: string, multivalued: true }
      ppc_pvr:             { range: string }
      socket_or_interface: { range: string }

  CPU:          { is_a: HardwareComponent, class_uri: wd:Q5300,   annotations: { mime_type: entity/x-vnd.sen-labs.entity.cpu } }
  GPU:          { is_a: HardwareComponent, class_uri: wd:Q183484, annotations: { mime_type: entity/x-vnd.sen-labs.entity.gpu } }
  Chipset:      { is_a: HardwareComponent, class_uri: wd:Q182656, annotations: { mime_type: entity/x-vnd.sen-labs.entity.chipset } }
  SoC:          { is_a: HardwareComponent, class_uri: wd:Q610398, annotations: { mime_type: entity/x-vnd.sen-labs.entity.soc } }
  MCU:          { is_a: HardwareComponent, class_uri: wd:Q165678, annotations: { mime_type: entity/x-vnd.sen-labs.entity.mcu } }
  PeripheralIP: { is_a: HardwareComponent, class_uri: wd:Q178593, annotations: { mime_type: entity/x-vnd.sen-labs.entity.peripheral-ip } }

  TechnicalDatasheet:
    is_a: Entity
    class_uri: schema:TechArticle
    annotations:
      mime_type: document/x-vnd.sen-labs.document.datasheet
    attributes:
      doc_number:   { range: string, slot_uri: dcterms:identifier }
      revision:     { range: string, slot_uri: schema:version }
      doc_kind:     { range: DatasheetKind }
      publish_date: { range: date, slot_uri: dcterms:issued }

  HardwareCompatibility:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.compatible-with
      forward_label: compatible_with
      inverse_label: compatible_with
      forward_uri: schema:isRelatedTo
    attributes:
      source: { range: HardwareComponent, required: true }
      target: { range: HardwareComponent, required: true }
      interface: { range: string }

  HardwareComposition:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.integrates
      forward_label: integrates
      inverse_label: integrated_in
      forward_uri: dcterms:hasPart
      inverse_uri: dcterms:isPartOf
    attributes:
      source: { range: HardwareComponent, required: true }
      target: { range: HardwareComponent, required: true }

  ArchitectureSuccession:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.succeeds
      forward_label: succeeds
      inverse_label: succeeded_by
      forward_uri: wdt:P155
      inverse_uri: wdt:P156
    attributes:
      source: { range: HardwareComponent, required: true }
      target: { range: HardwareComponent, required: true }
      backward_compatible: { range: boolean }

  DocumentsHardware:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.documents
      forward_label: documents
      inverse_label: documented_by
      forward_uri: schema:about
    attributes:
      source: { range: TechnicalDatasheet, required: true }
      target: { range: HardwareComponent, required: true }
      volume: { range: string }

  DocumentSupersession:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.supersedes
      forward_label: supersedes
      inverse_label: superseded_by
      forward_uri: dcterms:replaces
      inverse_uri: dcterms:isReplacedBy
    attributes:
      source: { range: TechnicalDatasheet, required: true }
      target: { range: TechnicalDatasheet, required: true }
      relation_kind: { range: DocRelationKind }

enums:
  ISAType:
    permissible_values:
      x86:       { meaning: wd:Q192638 }
      x86_64:    { meaning: wd:Q272629 }
      ARM32:     { meaning: wd:Q213250 }
      ARM64:     { meaning: wd:Q11205601 }
      RISC_V:    { meaning: wd:Q18394037 }
      PowerPC:   { meaning: wd:Q201723 }
      PowerPC64: { meaning: wd:Q201723 }
      MIPS:      { meaning: wd:Q178283 }
  BitWidth:
    permissible_values: { bit_16: {}, bit_32: {}, bit_64: {} }
  EndiannessType:
    permissible_values: { LE: {}, BE: {}, Bi: {} }
  DatasheetKind:
    permissible_values:
      datasheet: {}
      register_reference: {}
      specification_update_errata: {}
      programming_manual: {}
      thermal_mechanical_guide: {}
      application_note: {}
  DocRelationKind:
    permissible_values: { revision_update: {}, errata_for: {}, companion_volume: {} }
```

#### D.2 x86 Architecture Seed (`hw_arch.json`)
```json
{
  "families": [
    {
      "codename": "Raptor Lake",
      "vendor_pci": "8086",
      "component_kind": "cpu",
      "isa": "x86_64",
      "bit_width": 64,
      "microarchitecture": "Raptor Cove / Gracemont",
      "socket": "LGA 1700",
      "predecessor": "Alder Lake",
      "successor": "Arrow Lake",
      "compatible_chipsets": ["Intel 600 Series PCH", "Intel 700 Series PCH"],
      "integrated_gpus": ["UHD Graphics 770", "UHD Graphics 730"]
    }
  ]
}
```

#### D.3 PowerPC Architecture Seed (`ppc_arch.json`)
```json
{
  "families": [
    {
      "codename": "G4 (Apollo 7)",
      "model": "MPC7457",
      "pvr_hex": "8002",
      "vendor": "Motorola / Freescale",
      "isa": "PowerPC",
      "bit_width": 32,
      "endianness": "BE",
      "simd": "AltiVec/VMX",
      "predecessor": "MPC7455",
      "successor": "MPC7448",
      "compatible_chipsets": ["UniNorth 2", "Intrepid", "MV64360"]
    },
    {
      "codename": "POWER9 (Nimbus)",
      "model": "POWER9",
      "pvr_hex": "004E",
      "vendor": "IBM",
      "isa": "PowerPC64",
      "bit_width": 64,
      "endianness": "Bi",
      "simd": "VSX",
      "predecessor": "POWER8",
      "successor": "POWER10",
      "of_compatible": "ibm,power9"
    }
  ]
}
```