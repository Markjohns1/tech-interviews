# Digital Forensics & Incident Response (DFIR) Basics

DFIR focuses on identifying, investigating, and mitigating cyber threats.

## Windows Forensics Artifacts

Artifacts are traces of user or system activity left on a computer.

### 1. Registry Hives
- **SOFTWARE:** Contains installed applications and OS settings.
- **SYSTEM:** Hardware configurations and control sets.
- **SAM:** Security Account Manager (local users/passwords).
- **NTUSER.DAT:** User-specific settings, recently accessed files, and typed URLs.

### 2. Execution Artifacts
- **Prefetch (.pf):** Files designed to speed up application launch. Contains information about the last time a program was run.
- **Shimcache (AppCompatCache):** Tracks executable files and their properties for compatibility.
- **Amcache.hve:** Records information about programs that were executed on the system.

### 3. Forensic Imaging
- **Physical Image:** Bit-for-bit copy of the entire drive (includes deleted files/unallocated space).
- **Logical Image:** Copy of specific files and directories.
- **Memory Image:** Capture of the RAM (volatile data like running processes, network connections, and passwords).

## The PICERL Framework (SANS)
1. **Preparation:** Setting up tools and policies.
2. **Identification:** Detecting the incident.
3. **Containment:** Limiting the damage.
4. **Eradication:** Removing the threat.
5. **Recovery:** Restoring systems to normal.
6. **Lessons Learned:** Post-incident review.

## Tools of the Trade
- **Autopsy:** GUI-based forensics platform.
- **Volatility:** Memory forensics framework.
- **FTK Imager:** Forensic imaging and data preview.
- **Velociraptor:** Advanced endpoint visibility and collection.
