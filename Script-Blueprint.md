## Overview
I Used a blueprint framework that makes it easy for security teams to execute techniques often attributed to threat actor activity inside MacOS environments without dependencies. The blueprint keeps the scripts 100% stand-alone, modular, interoperable, and easy to maintain, deploy, and execute native MacOS tools.


The design relies on a strict execution flow and global controls to ensure consistency and adaptability. Every part of the script serves a purpose.

The objective is clear—emulate threat actors using the same tools they’d use and maintain a structure that’s both predictable and flexible for automation. This blueprint isn’t about overcomplicating; it’s about getting the job done right, with precision and clarity.

## Script Assumptions
- Global variables are properly set based on user input.
- Utility functions (`validate_*`, `encode_output`, `encrypt_output`, etc.) are defined elsewhere.
- `discover_*()` functions handle their own logging within their execution.

## Purpose
- Orchestrate security checks, process output, and exfiltrate data based on user-defined flags.

## Requirements
- Implement `main()` as a high-level orchestrator.
- Use global variables as execution switches.
- Centralize logging and exfiltration logic in `main()`.
- Execute utility functions within `main()` based on global variables and logic flow.
- Follow the specified execution priority order.


## Execution Control
 - Global variables act as switches for function execution
 - `main()` determines execution order based on set flags
 - Default settings ensure consistent behavior if user input is missing

## Function Execution Priority
1. **Validation**
2. **Technique Function Execution**
3. **Output Processing**
4. **Logging**
5. **Exfiltration**


## Function Execution Logic Flow

### 1. Validation
#### Required logic flow:
- `if (EXFIL && EXFIL_METHOD == "dns")`: `validate_dns()`
- `if (ENCODE)`: `validate_encoding()`
- `if (ENCRYPT)`: `validate_encryption()`
- `if (CHUNK_SIZE)`: `validate_chunk_size()`
- `if (SUDO_MODE)`: `validate_sudo_mode()`
- `if (VERBOSE)`: `validate_verbose_mode()`
- `validate_security_checks()`
- `if (LOG_ENABLED)`: `validate_log_enabled()`

### 2. Technique Function Execution
- `if (EDR)`: `discover_edr()`
- `if (AV)`: `discover_av()`
- `if (FIREWALL)`: `discover_firewall()`
- `if (MRT)`: `discover_mrt()`
- `if (GATEKEEPER)`: `discover_gatekeeper()`
- `if (XPROTECT)`: `discover_xprotect()`
- `if (TCC)`: `discover_tcc()`
- `if (OST)`: `discover_ost()`
- `if (HIDS)`: `discover_hids()`

### 3. Output Processing
#### Required logic flow:
- `if (LOG_ENABLED || EXFIL)`: 
  - `if (LOG_ENABLED)`: write output to log
  - `if (EXFIL)`: exfiltrate data
- `else`: print output to stdout



## Function Variable Map

### Function Execution Dependency Map
This map outlines the conditional execution of functions based on global variables. If the mapped global variable is true, the corresponding function executes. If false, the function is skipped. This ensures efficient and targeted execution of discovery techniques based on user-specified parameters.

### 1. Validation Functions
- `validate_dns()`: **depends_on**: `EXFIL`, `EXFIL_METHOD`
- `validate_encoding()`: **depends_on**: `ENCODE`
- `validate_encryption()`: **depends_on**: `ENCRYPT`, `ENCRYPT_KEY`
- `validate_chunk_size()`: **depends_on**: `CHUNK_SIZE`
- `validate_sudo_mode()`: **depends_on**: `SUDO_MODE`
- `validate_verbose_mode()`: **depends_on**: `VERBOSE`
- `validate_security_checks()`: **depends_on**: `EDR`, `FIREWALL`, `HIDS`, `AV`, `GATEKEEPER`, `XPROTECT`, `MRT`, `TCC`, `OST`
- `validate_log_enabled()`: **depends_on**: `LOG_ENABLED`

### 2. Technique Functions 
Execute technique functions based on global variables:
- `discover_edr()`: **depends_on**: `EDR`
- `discover_av()`: **depends_on**: `AV`
- `discover_firewall()`: **depends_on**: `FIREWALL`
- `discover_mrt()`: **depends_on**: `MRT`
- `discover_gatekeeper()`: **depends_on**: `GATEKEEPER`
- `discover_xprotect()`: **depends_on**: `XPROTECT`
- `discover_tcc()`: **depends_on**: `TCC`
- `discover_ost()`: **depends_on**: `OST`
- `discover_hids()`: **depends_on**: `HIDS` 

### 3. Output Processing Functions
- Encode output (**depends_on**: `ENCODE`)
- Encrypt output (**depends_on**: `ENCRYPT`)

### 4. Logging and Exfiltration Functions
- Log processed output (**depends_on**: `LOG_ENABLED`, `EXFIL`)
- Exfiltrate data (**depends_on**: `EXFIL`, `EXFIL_METHOD`)

---

## Function Hierarchy and Interoperability
```plaintext
main()
|
├─── 1. Validation
|    ├─── validate_dns()
|    |    └─── resolve_domain()
|    ├─── validate_encoding()
|    ├─── validate_encryption()
|    |    └─── check_openssl_availability()
|    ├─── validate_chunk_size()
|    ├─── validate_sudo_mode()
|    ├─── validate_verbose_mode()
|    ├─── validate_security_checks()
|    └─── validate_log_enabled()
|         └─── check_write_permissions()
|
├─── 2. Technique Function Execution
|    ├─── discover_edr()
|    |    ├─── cmd_ps()
|    |    ├─── cmd_ls_app_files()
|    |    └─── cmd_sp_app()
|    ├─── discover_av()
|    |    ├─── cmd_ps()
|    |    ├─── cmd_ls_app_files()
|    |    └─── cmd_sp_app()
|    ├─── discover_firewall()
|    ├─── discover_mrt()
|    ├─── discover_gatekeeper()
|    ├─── discover_xprotect()
|    ├─── discover_tcc()
|    └─── discover_ost()
|         ├─── cmd_ps()
|         ├─── cmd_ls_app_files()
|         └─── cmd_sp_app()
|
├─── 3. Output Processing
|    ├─── encode_output()
|    |    ├─── base64_encode()
|    |    └─── hex_encode()
|    └─── encrypt_output()
|         └─── openssl_encrypt()
|
└─── 4. Logging and Exfiltration
     ├─── log_to_stdout()
     ├─── log_to_file()
     |    └─── rotate_log()
     └─── exfil_data()
          ├─── exfil_http()
          |    ├─── chunk_data()        # Breaks data into smaller chunks for HTTP exfiltration
          |    └─── send_http_request() # Sends data via an HTTP POST request
          └─── exfil_dns()
               ├─── create_dns_queries()  # Converts data into DNS query format
               └─── send_dns_request()    # Sends DNS queries to the specified exfiltration domain
                   └─── resolve_domain()  # Resolves the exfiltration domain for DNS requests

