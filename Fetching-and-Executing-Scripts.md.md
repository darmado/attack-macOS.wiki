# attackmacos.sh Wiki

## Overview
`attackmacos.sh` is a script designed to fetch and execute various techniques from the attack-macOS repository. It supports multiple methods for downloading scripts and is tailored for macOS environments.

## Usage
The basic syntax for using `attackmacos.sh` is as follows:

```sh
./attackmacos.sh --<method> tactic=<Tactic> ttp=<TTP> --args=<arguments>
```


### Available Methods
- **`--curl`**: Use `curl` to download the script.
- **`--wget`**: Use `wget` to download the script.
- **`--osascript`**: Use AppleScript to download the script.

### Available Tactics
The following tactics are available:
- **Credential_Access**
- **Discovery**
- **Initial_Access**
- **Execution**
- **Persistence**
- **Privilege_Escalation**
- **Defense_Evasion**
- **Credential_Exfiltration**
- **Impact**

### TTP Arguments
TTP arguments are unique to each TTP. Use --args=--help to print available TTP arguments."

## Examples

1. **Using curl to fetch a script**:
   ```
   ./attackmacos.sh --curl tactic=credential_access ttp=accounts --args=--help
   ```

2. **Using wget to fetch a script**:
   ```
   ./attackmacos.sh --wget tactic=discovery ttp=accounts --args='--verbose --log'
   ```

3. **Using osascript to fetch a script**:
   ```
   ./attackmacos.sh --osascript tactic=initial_access ttp=accounts --args='--enable'
   ```

